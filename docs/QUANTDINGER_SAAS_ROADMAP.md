# QuantDinger 二次开发路线图（多资产多租户 SaaS）

> 决策：以 QuantDinger v5.6.1 为底座，做多资产、多租户 SaaS 产品。
> 底座仓库：`OpenByteInc/QuantDinger`（后端）+ `OpenByteInc/QuantDinger-Vue`（前端），Apache-2.0。

## 一、底座架构速览

```
┌──────────────────────────────────────────────────────────────┐
│  前端 QuantDinger-Vue (Vue + Ant Design Vue)                  │
│  views: strategy-center / backtest-center / strategy-ide /    │
│         indicator-ide / broker-accounts / billing / ...       │
└──────────────────────────┬───────────────────────────────────┘
                           │ nginx 反代
┌──────────────────────────▼───────────────────────────────────┐
│  后端 Flask + Gunicorn (backend_api_python)                   │
│  routes/: strategy / backtest_center / billing / auth / ...   │
│  services/: strategy_v2 / backtest / live_trading /           │
│             strategy_evolution / billing / factors / ...      │
└──┬──────────┬──────────┬──────────┬──────────┬───────────────┘
   │          │          │          │          │
PostgreSQL  Redis      Redis-Jobs  Kafka     Celery
(42 个 SQL 文件)  (缓存)     (任务队列)  (事件骨干)  (回测/AI 队列)
   │
   ├── trading-worker / strategy-dispatcher / strategy-evaluator
   ├── kafka-audit-worker / scheduler-worker
   └── Prometheus + Grafana + Alertmanager
```

### 关键能力（开箱即用）

| 能力 | 状态 | 说明 |
| :--- | :--- | :--- |
| 多用户隔离 | ⚠️ 部分具备 | 有用户账号、角色和大量 user_id 级隔离；源码扫描未发现通用 tenant_id / organization_id / workspace_id 模型。单用户 SaaS 可复用，团队/组织租户和跨用户成员权限仍需开发 |
| 计费 | ✅ | billing_service：会员套餐、积分、VIP、Stripe + USDT 支付 |
| 多资产 | ✅ | 币圈（6 交易所）/ 美股 / 港股 / A股 / 外汇 / 期货 |
| 多券商 | ✅ | Binance / OKX / Bitget / Bybit / Gate / HTX / IBKR / Alpaca / Tiger / Webull |
| 回测 | ✅ | 策略 V2 运行时 + 1346 行指标 + Walk-Forward + Deflated Sharpe + PBO |
| 策略演化 | ✅ | 参数空间搜索 + 约束 + 蒙特卡洛 + 参数热力图 |
| AI | ✅ | LiteLLM 多模型（OpenAI/AtlasCloud/OpenRouter）+ Agent Gateway + MCP |
| 实盘 | ✅ | 模拟/实盘/网格，Kafka 事件驱动，分布式 worker |
| 品牌 | ✅ | `.env` 中 `BRAND_*` 一键换品牌（名称/Logo/版权/联系方式） |

## 二、二次开发路线（四阶段）

### Phase 1：跑起来 + 换品牌（1-2 天）

1. 本地 Docker 部署（`install.sh` 或 `docker compose up`）
2. 配置 `.env`：PostgreSQL/Redis 密码、LLM Provider、品牌信息
3. 换品牌：`BRAND_APP_NAME` / `BRAND_LOGO_*` / `BRAND_COPYRIGHT` / `BRAND_CONTACT_*`
4. 验证：登录、回测、模拟盘全流程跑通

### Phase 2：SaaS 化与租户隔离（需先完成差距审计）

1. 邮箱：先配置 SMTP 并验证注册验证码可达；源码默认允许注册，但 SMTP 留空时用户无法完成邮件验证
2. 租户模型：先明确是「每个注册用户独立账户」还是「组织/团队租户」。源码现有主要是 user_id 级隔离，暂未发现通用 tenant/org/workspace 模型；如需团队空间，先实现 tenant、membership、role、邀请和 tenant-scoped 数据访问
3. 安全验收：逐条审计 API 的用户/租户数据边界、后台管理员边界、API token scope、速率限制，再开放公网注册
4. 计费：在测试模式验证套餐、Stripe webhook / USDT 对账、失败/退款/重复通知和额度授予，再开启正式扣费
5. 配额：把策略数、回测并发/次数、数据与 AI 调用额度和套餐权益绑定，并验证超额行为
6. 当前默认值：`BILLING_ENABLED=false`、`STRIPE_PAY_ENABLED=false`、`USDT_PAY_ENABLED=false`；不要在未填支付凭据、收款地址和 webhook URL 时直接打开

Phase 2 源码配置审计见 `docs/PHASE2_SAAS_READINESS.md`。

### Phase 3：差异化功能（1-3 周）

从 QuantPlatform 移植我们的独特能力：

| 功能 | 移植方式 | 难度 |
| :--- | :--- | :--- |
| 多智能体委员会演化 | 新增 `services/committee/`，复用其 `strategy_evolution` 引擎 | 中 |
| 持续进化闭环 | 新增 scheduler 任务：shadow → 分析 → 再演化 | 中 |
| 实时 WS 模拟盘 | 复用其 `live_trading` + `execution_streams`，加 WS 订阅 | 低 |
| 确定性回放 | 回测结果加 `run_id` 哈希 + 数据版本快照 | 低 |
| 资金费结算 | 其回测已有 `strategy_funding_fees` 迁移，补全 8H 结算 | 低 |
| 审批门禁 | 策略上线前加人工审核状态机 | 低 |

### Phase 4：上线运营（持续）

1. 部署：AWS Marketplace 或自建服务器（`deploy/aws-marketplace/`）
2. 监控：Prometheus + Grafana + Alertmanager（已内置）
3. 备份：PostgreSQL 定时备份
4. 合规：用户协议、隐私政策（前端已有 Legal Modal）

## 三、注意事项

1. **许可证**：Apache-2.0，可商用、可闭源修改，但需保留版权声明
2. **上游同步**：建议 fork 仓库，定期 `git pull` 上游更新（他们迭代很快，v5.6.1）
3. **不要动核心**：`strategy_v2/runtime.py`、`live_trading/`、`backtest/` 是核心引擎，二次开发尽量在外层加功能，不要改引擎
4. **数据库**：PostgreSQL 18，43 个迁移文件，升级时注意兼容
5. **前端独立仓库**：后端改动涉及 API 时，前端在 `QuantDinger-Vue` 仓库同步修改

## 四、与 QuantPlatform 的关系

| | QuantPlatform | QuantDinger SaaS |
| :--- | :--- | :--- |
| 定位 | 个人币圈量化研究 | 多资产多租户 SaaS 产品 |
| 仓库 | `jervis829/QuantPlatform` | fork `OpenByteInc/QuantDinger` |
| 状态 | 保留（研究/实验） | 新产品（二次开发） |
| 关系 | 移植差异化功能到 SaaS | 底座 |

> QuantPlatform 继续作为研究平台保留；SaaS 产品基于 QuantDinger 二次开发，
> 按需把 QuantPlatform 的委员会演化、持续闭环等能力移植过去。
