# ADR-001：QuantDinger 组织/团队租户模型

- **状态**：已接受为目标；尚未在 QuantDinger 产品源码实现
- **日期**：2026-10-27
- **范围**：Phase 2 SaaS tenancy foundation

## 背景

目标产品明确选择组织/团队租户：一个客户组织可邀请多位用户，在组织内共享策略、研究/回测资源和套餐额度，并按组织管理成员权限与账单。

对 QuantDinger 当前源码的只读检查发现：有 `qd_users.role` 和大量资源表的 `user_id` 隔离，但没有通用 `tenant_id`、`organization_id`、`workspace_id` 模型。SQL migration 静态扫描到 107 个唯一表：67 个含直接 `user_id`，0 个含 `tenant_id`；另有 40 个无直接 `user_id`，23 个表定义包含 `user_id DEFAULT 1`，均需逐表审查归属。`user_id` 级隔离不能直接满足组织共享与团队权限。现有库中存在大量账户、策略、订单、回测、AI、Agent、市场等表；必须按数据归属分类并逐 API/后台任务迁移，不能只新增组织表或直接把所有 user_id 改成 tenant_id。静态 inventory 详见 `docs/QUANTDINGER_TENANT_INVENTORY.md`。

## 决策

### 1. 用户与租户是不同主体

- `users`：身份主体，可属于多个组织；登录、MFA、会话仍属于用户。
- `tenants`：付费客户组织/工作区，拥有共享业务资源、套餐与额度。
- `tenant_memberships`：用户与组织的关联及组织角色；用户离开组织后不删除组织数据。
- 每个请求在身份认证后解析**显式选中的 tenant**，并校验该用户的 membership 状态；不可相信客户端只提供的 tenant ID。
- 平台管理员权限与组织角色分离；平台 `admin` 不能被普通组织角色映射或升级。

### 2. 初始组织角色

- `owner`：唯一或可转移的组织所有者；管理账单、成员和全部资源。
- `admin`：管理成员与组织配置，不能绕过平台安全策略。
- `trader`：管理策略、账户连接与交易相关操作（仍受产品环境/风险门禁约束）。
- `analyst`：读取组织研究数据、创建分析和回测；无真实交易权限。
- `viewer`：只读。

采用 deny-by-default 权限矩阵。实时交易权限要单独 scope、强确认和审计，不从 `owner`/`admin` 角色自动推导。

### 3. 建议数据模型

```text
qd_tenants(
  id, slug, display_name, status, created_by_user_id,
  billing_customer_ref, created_at, updated_at
)
qd_tenant_memberships(
  tenant_id, user_id, role, status, joined_at,
  invited_by_user_id, UNIQUE(tenant_id, user_id)
)
qd_tenant_invitations(
  id, tenant_id, email_normalized, role, token_hash,
  expires_at, accepted_at, invited_by_user_id, created_at
)
qd_tenant_audit_events(
  id, tenant_id, actor_user_id, action, resource_type,
  resource_id, request_id, metadata_json, created_at
)
```

正式 schema 按 QuantDinger 当前 PostgreSQL migration 规范、命名和 ID 类型实现。邀请 token 只存 hash，具有短时效、一次性使用和重发失效规则。

### 4. 资源归属规则

- **租户拥有**：策略与版本、脚本/指标、回测和研究运行、回测报告、共享 watchlist/universe、组织配置、组织 Agent 项目和组织账单/额度。
- **用户拥有**：登录凭据、MFA、OAuth link、个人会话、个人偏好；个人通知/草稿默认个人私有。
- **凭据和账户连接**：必须确定是 user-private 还是 tenant-shared；默认 private/secret，采用最小权限，不能因共享策略而自动暴露 API secret。共享凭据另做显式授权、加密密钥隔离与审计。
- **平台全局**：公开市场数据、公开社区目录、系统配置等不应复制到 tenant；私有草稿/收藏需明确归属。

对租户拥有的业务资源保留 `created_by_user_id`/操作用户审计字段，并增加非空 `tenant_id`。查询、更新、删除、关联加载、批量操作均须同时约束 tenant。租户归属链（例如交易单→策略→租户）需要数据库约束或服务层不变量，防止拼接跨租户 ID。

### 5. API / worker 安全规则

- 当前 `login_required` 只设置 `g.user`、`g.user_id`、`g.user_role`，不设置 tenant context。实现时由 tenant middleware/service 校验选定 tenant membership 后创建不可由 body/query 覆盖的 `tenant_context`；组织角色不得复用平台 `g.user_role`。
- 源码扫描发现多处 `user_id or 1` / 默认 user 1 路径，特别在 backtest job、exchange credential resolution、execution streams、grid/live trading。租户资源的请求和 worker 路径必须去除隐式 tenant authority：缺少 actor/tenant context 时 fail closed。
- 数据访问层的租户资源方法必须强制接收 tenant context；禁止没有 tenant scope 的通用读写入口服务用户请求。
- 跨租户资源 ID 的读/写统一返回不泄露对象存在性的响应，并写安全审计事件。
- 异步任务消息必须携带 `tenant_id`、actor/service identity、resource ID；worker 执行前重新校验租户状态和资源归属。定时任务、webhook、scheduler、Kafka/Redis/Celery 任务不可依赖请求线程上下文。
- Agent/API tokens 必须绑定创建者和 tenant；请求 scope 不得高于 token scope 与该成员角色权限的交集。成员移除/租户停用后支持撤销。
- 指标、缓存键、对象存储路径、导出/报告 URL、日志上下文都要纳入租户边界，避免数据侧信道和缓存串租。
- 计费/额度和幂等键按 tenant 归属；重复 webhook 不得重复授予额度；成员个人额度与组织额度不得混用。

## 分阶段实现顺序

### T0：完整数据与 API 清单（先做）

1. 枚举 `init.sql`、41 个额外 SQL migration/schema 文件、所有表和动态创建表。
2. 标注每表 `global / user-private / tenant-owned / secret / ledger` 归属，以及数据保留/删除规则。
3. 将 API 路由、后台 worker、webhook、定时任务映射到表和访问控制；发现无 user ownership 或默认 `user_id=1` 的历史路径。
4. 建立资源访问图与角色权限矩阵；逐个标出 exchange credentials、orders、positions、fills、agent jobs 的安全策略。

### T1：身份与租户骨架

1. 新增 tenants/memberships/invitations/audit migration、索引、唯一约束与外键。
2. 新建组织/切换组织 API 与服务；验证 membership 后下发 tenant context。
3. 实现邀请生命周期、角色管理、成员移除和 owner transfer。
4. 在 API/unit/integration tests 建立两个租户、跨租户不可见/不可写的基准测试。

### T2：资源逐域迁移

按风险和依赖分批：身份/组织配置 → 策略/版本/脚本 → 回测/研究/报表 → AI/Agent → 券商账户/订单/持仓 → 账单/额度。每一批都需：

1. 扩展 schema 并为现存用户创建个人 tenant，原资源映射到该 tenant，保留 user_id 作为 creator/actor。
2. 双读/影子比对旧 user_id scope 与新 tenant scope；无法确定归属的数据进入隔离队列，禁止猜测共享。
3. 回填 tenant_id、验证无 orphan、创建约束/索引，再切换 tenant-aware 查询。
4. 运行跨租户 IDOR、并发、异步任务、导出/缓存测试；通过后才将 tenant_id 设为 NOT NULL。

### T3：组织套餐与公开 SaaS

1. 套餐、额度、支付客户、订阅和 webhook 以 tenant 为主体，用户只是发起支付/管理的 actor。
2. 先 Stripe sandbox；覆盖支付成功/失败、续费/取消/退款、重复 webhook、成员移除和额度耗尽。
3. 配好 SMTP 后验证邀请邮件/验证码/重置密码，测试过期、重放、枚举和限流。
4. 完成权限与租户隔离验收、备份恢复演练及安全审查后，再开放注册和正式支付。

## 验收标准

- 两个组织的普通成员不能通过改变 ID、分页过滤器、导出链接、WebSocket、后台任务参数或缓存键访问彼此资源。
- 一个用户加入多个组织时，切换 tenant 后所有 API、异步任务和账单均只在当前组织上下文运行。
- 成员移除后，其 session/token 与排队中的敏感任务不能继续访问组织资源；所有变更可审计。
- 用户 private credentials 不因组织资源共享泄露；secret 不进入 UI/API 日志。
- 旧数据迁移可重跑、可核对、可回滚；无法确定归属时 fail closed。
- 组织套餐/支付幂等；共享额度扣减在并发下正确，不会超额或跨租户消费。

## 实施边界

本 ADR 是目标架构与安全门槛，不表示当前产品已经有组织租户。当前 Arena 仓库是 QuantPlatform；实际后端/前端实现必须在用户控制的 QuantDinger fork/worktree 中落地，不能把本仓库的文档提交当成线上部署或 QuantDinger 代码变更。
