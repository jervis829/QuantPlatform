# Phase 2：SaaS 就绪度审计与实施顺序

> 本文基于本地检查的 `OpenByteInc/QuantDinger` 后端/前端源码；不能读取用户 Mac 上实际运行的容器或 `.env`。在生产实例应用任何开关前，先在本机备份 `.env` 与 PostgreSQL。

## 当前源码审计

| 项目 | 源码默认/现状 | SaaS 影响 |
| :--- | :--- | :--- |
| 注册 | `ENABLE_REGISTRATION=true`；注册和快捷登录会检查该开关 | 对外开放前应结合反滥用/邮箱验证和限流验证，不要只开注册开关 |
| 邮箱验证 | `email_service` 用 SMTP 发验证码；`.env.example` 的 SMTP 主机、用户、密码为空 | SMTP 未配置时验证码邮件无法投递，注册/找回密码流程不可用 |
| 用户/租户 | 有 user 账号、角色和大量 user_id 级访问边界；源码扫描未找到通用 `tenant_id`、`organization_id`、`workspace_id` 模型 | 适合个人用户账户模式的起点；不等于组织/团队租户。团队账单、邀请成员、角色和跨用户资源共享需要新增领域模型及全链路数据隔离 |
| 收费 | `BILLING_ENABLED=false` | 积分/会员收费当前关闭 |
| Stripe | `STRIPE_PAY_ENABLED=false`，密钥/webhook 为空 | 必须在 Stripe 测试模式配置密钥、商品/价格和 webhook，再验证签名及重复事件处理 |
| USDT | `USDT_PAY_ENABLED=false`，收款地址为空 | 不应启用；上线前需明确链、收款地址、订单确认和人工对账流程 |
| SaaS deployment hint | `QUANTDINGER_DEPLOYMENT_MODE=self_hosted` | hosted 模式影响 agent token 的默认行为；切换前需审核 live-trading token、权限和风险确认逻辑 |
| 套餐 | 支持 admin API 管理套餐；默认价格/积分变量存在 | 先定产品套餐和额度策略，勿在缺乏测试情况下让价格配置触发真实支付 |

## 安全推进顺序

### 2A. 部署验收（不改生产收费开关）

1. Mac 上确认镜像版本、`docker compose ps`、服务健康状态及数据卷备份。
2. 验证管理员登录、注册验证码（需 SMTP）、密码重置、退出/会话失效。
3. 用两个普通用户分别创建策略/回测等资源，尝试访问对方资源，确认越权请求失败；用普通账户验证所有管理员接口拒绝访问。
4. 保持 `BILLING_ENABLED=false`、`STRIPE_PAY_ENABLED=false`、`USDT_PAY_ENABLED=false`；先不配置真实券商密钥，不启用真实交易。

### 2B. 决定租户边界（编码前的产品门槛）

- **模式 A：个人账户即租户**：每个用户独立账户/账单，用户之间不共享策略、资金账户或报表。可在现有 user_id 隔离基础上加严格测试、套餐配额和运营后台。
- **模式 B：组织/团队租户**：一个组织下有多个成员、角色、邀请、共享资源和统一账单。需要设计 `tenant`/`membership` 等实体，并让每个受保护资源/API/后台任务都带 tenant context；只加一张 tenant 表不构成安全隔离。

默认建议：如果产品面向团队/机构，采用模式 B；先做威胁建模和数据边界清单，再实现迁移和逐资源 tenant scoping，最后才开放注册收费。若目标是个人量化用户，则模式 A 可以先上线验证市场。

### 2C. 测试支付与套餐

1. 确定套餐、价格、额度、超额策略、退款/取消规则和客服流程。
2. 配置 Stripe test keys、产品/价格 ID、成功/取消 URL 和 webhook endpoint；通过测试卡覆盖成功、失败、重复 webhook、退款、套餐变更。
3. USDT 如确需启用，先只配置选定网络的收款地址，完成小额测试和订单/链上确认对账；链上转账不可逆，展示网络与地址风险提示。
4. 建立账单和额度的审计记录、幂等处理和运营告警；通过验收后再切正式密钥。

## 当前阻塞项

- 用户尚未给出 SaaS 产品名/域名、客服邮箱、套餐/币种和租户模式。
- 用户 Mac 上的部署已由用户确认可访问，但当前 Agent 无法连接该 Mac/Docker，不能代为读取容器、修改 `.env` 或查看实际运行版本。
- 当前 Arena 工作分支属于 `QuantPlatform`，不是 QuantDinger fork；本分支能承载设计/审计文档，但不能把此处文档提交误当作已修改线上 QuantDinger 产品代码。产品代码开发应在已 fork 的 QuantDinger 后端/前端仓库工作区内进行，并保留上游许可证声明。
