# shiyi-work

独立产品与工程实验室，专注于自托管产品、开发工具、Telegram 生态和可复现的基础设施。

我们把想法做成可以运行、可以验证、可以继续维护的项目。公开仓库提供实现、文档和工程实践，内部项目则服务于产品开发、部署和长期维护。

## 重点项目

| 项目 | 简介 |
| --- | --- |
| [Private Chat](https://github.com/shiyi-work/private-chat) | 自托管私聊系统，覆盖服务端、桌面端、Android、iOS 和文档 |
| [X-ray](https://github.com/shiyi-work/X-ray) | Python/Django 与 Vue 管理平台，包含节点、订阅和运维能力 |
| [Shop](https://github.com/shiyi-work/shop) | Django 与 Vue 的自托管商城和运营平台 |
| [zhpay](https://github.com/shiyi-work/zhpay) | Telegram 交易平台与 Vben 管理端的持续开发仓库 |
| [AWS Account Platform](https://github.com/shiyi-work/aws-account-platform) | AWS 多账户资源清单、跨账户角色和操作审计平台 |
| [MTProxyL](https://github.com/shiyi-work/MTProxyL) | Telegram MTProto 代理管理与面板工具 |
| [Telegram Bark Monitor](https://github.com/shiyi-work/telegram-bark-monitor) | Telegram 私聊转发到 Bark，包含中文管理面板和发布流程 |
| [Sub2API CodexZH](https://github.com/shiyi-work/sub2api-codexzh) | Go 服务与前端工作区，包含账号、网关和安全检查 |

## 项目地图

### 产品与平台

- [private-chat](https://github.com/shiyi-work/private-chat)　多端私聊系统
- [X-ray](https://github.com/shiyi-work/X-ray)　节点和订阅管理平台
- [shop](https://github.com/shiyi-work/shop)　自托管商城和运营后台
- [zhpay](https://github.com/shiyi-work/zhpay)　Telegram 交易平台
- [aws-account-platform](https://github.com/shiyi-work/aws-account-platform)　AWS 多账户管理

### Telegram 与网络工具

- [MTProxyL](https://github.com/shiyi-work/MTProxyL)　MTProto 代理管理
- [mtproxy-telegram-bridge](https://github.com/shiyi-work/mtproxy-telegram-bridge)　Telegram MTProxy 桥接服务
- [telegram-bark-monitor](https://github.com/shiyi-work/telegram-bark-monitor)　Telegram 到 Bark 的消息转发
- [nile](https://github.com/shiyi-work/nile)　TRON 测试网工具
- [v2ray](https://github.com/shiyi-work/v2ray)　V2Ray 安装和管理脚本

### 客户端与下游项目

- [hiddify-app](https://github.com/shiyi-work/hiddify-app)　Hiddify App 下游定制
- [hiddify-core](https://github.com/shiyi-work/hiddify-core)　Hiddify Core 下游构建
- [tdesktop-custom](https://github.com/shiyi-work/tdesktop-custom)　Telegram Desktop 定制构建
- [claude-desktop-zh-cn](https://github.com/shiyi-work/claude-desktop-zh-cn)　Claude Desktop 中文界面补丁

## 工程实践

- 用 GitHub Actions 做源码检查、测试、构建和发布验证
- 根据任务的信任边界选择 GitHub-hosted 或组织自托管 runner
- 对 Docker、发布凭据、生产操作和外部服务保持单独的验证边界
- 为关键项目保留 README、运行说明、回退信息和变更记录
- 让失败结果保留清晰的证据，方便后续定位和修复

## 参与项目

你可以从组织的公开仓库开始浏览，也可以通过 Issue 提交问题、建议或修复。

- [查看全部仓库](https://github.com/orgs/shiyi-work/repositories)
- [查看组织 Issue](https://github.com/orgs/shiyi-work/issues)
- [查看组织 Projects](https://github.com/orgs/shiyi-work/projects)

欢迎提交清晰、可复现的问题描述和小范围 pull request。
