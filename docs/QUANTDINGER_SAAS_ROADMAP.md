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
(43 个迁移)  (缓存)     (任务队列)  (事件骨干)  (回测/AI 队列)
   │
   ├── trading-worker / strategy-dispatcher / strategy-evaluator
   ├── kafka-audit-worker / scheduler-worker
   └── Prometheus + Grafana + Alertmanager
```

### 关键能力（开箱即用）

| 能力 | 状态 | 说明 |
| :--- | :--- | :--- |
| 多租户 | ✅ | user_service + 角色权限（admin/user），数据按 user_id 隔离 |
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

### Phase 2：SaaS 化配置（3-5 天）

1. 计费：配置会员套餐（`billing_service.save_membership_plans`）、Stripe/USDT 支付
2. 租户：注册/登录流程、角色权限、API Token（agent-tokens）
3. 限流：`backtest_limits`、功能配额（按套餐限制回测次数/策略数）
4. 邮件：`email_service`（注册验证、通知）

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
