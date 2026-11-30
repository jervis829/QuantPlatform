# Phase 1：QuantDinger 本地启动与品牌配置

## 当前准备情况

- 已检查 QuantDinger 后端 `v5.6.1`、Vue 前端源码；后端 577 个 Python 文件通过 `compileall` 语法检查，前端 `npm run build` 成功。
- 此运行环境没有 Docker，因此不能在此处启动/验证容器。Mac 上需要安装并启动 Docker Desktop。
- 沙箱里的临时 `.env` 使用安全随机凭据生成，但不纳入 Git、也不应复制到其他机器；在 Mac 安装目录重新运行 bootstrap/installer 生成该机自己的凭据。
- OpenRouter API key 目前未提供（配置为空）。回测可先用；AI 分析、策略生成等功能要等用户自行填入 key 才能调用。
- 品牌名和真实客服邮箱尚未收到；在品牌名/邮箱确定前不要对外发布默认品牌配置。

## Mac 启动步骤

1. 安装并启动 Docker Desktop，确认菜单栏 Docker 状态为 Running。
2. 在 Mac 终端执行官方安装脚本：

   ```bash
   curl -fsSLo /tmp/quantdinger-install.sh https://raw.githubusercontent.com/OpenByteInc/QuantDinger/main/install.sh
   bash /tmp/quantdinger-install.sh
   ```

   默认安装目录是 `~/quantdinger`。安装程序会生成本机 `.env` 中的数据库/Redis/应用密钥并启动 Compose 服务。
3. 检查服务：

   ```bash
   cd ~/quantdinger
   docker compose ps
   docker compose logs --tail=100 backend
   ```

4. 浏览器访问 `http://localhost:8888`，完成首次管理员登录；不要将初始密码、`.env`、券商 API 密钥提交到 Git 或发到聊天中。

## 配置品牌与模型

安装完成后，在 `~/quantdinger/.env` 设置品牌变量（把占位值替换成真实资料）：

```dotenv
BRAND_APP_NAME=你的产品名
BRAND_COPYRIGHT=© 2026 你的公司
BRAND_CONTACT_EMAIL=你的客服邮箱
BRAND_CONTACT_SUPPORT_URL=
BRAND_CONTACT_LIVE_CHAT_URL=
BRAND_CONTACT_FEATURE_REQUEST_URL=
LLM_PROVIDER=openrouter
OPENROUTER_API_KEY=在本机安全填写你的 OpenRouter key
```

可选 Logo/图标变量：`BRAND_LOGO_LIGHT_URL`、`BRAND_LOGO_DARK_URL`、`BRAND_LOGO_COLLAPSED_URL`、`BRAND_FAVICON_URL`。建议先放在 HTTPS 可访问的静态资源位置。修改后按官方 Compose 配置重启服务：

```bash
docker compose up -d
```

验证 `docker compose ps` 所有必需服务为 healthy/running，再检查登录、数据/市场页、回测。AI 功能另外验证模型调用。实盘券商凭据和真实资金操作留到后续阶段，Phase 1 不连接真实账户。

## 需要用户补充

- SaaS 产品正式名称
- 客服邮箱
- OpenRouter API key（仅在 Mac 本机 `.env` 填写，不要贴到聊天）
