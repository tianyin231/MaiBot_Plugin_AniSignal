# 更新日志

## v1.15.4 — 2026-12-11

- 通过独立仓库发布 MaiBot 插件，设置页从新仓库读取版本。
- 修复保存后无法刷新会话的问题。清除 Token 会在重载后继续生效，旧会话标识仍可查询和推送。
- 定时提醒按真实发言人识别重复请求。推送回执遇到临时错误时自动补报，远程附图逐跳校验公网地址。

## v1.15.3 — 2026-12-10

- 首次提供 MaiBot 原生插件，从 MaiBot 1.4.4 和 `maibot-plugin-sdk 2.20` 起支持，与 AstrBot 和 DSH 插件 v1.15.3 共用 AniSignal 服务端协议。
- 内置 MaiBot WebUI 侧边栏独立设置页（`webui.json` v2 自定义隔离页面），自适应亮暗主题，支持自动发现并一键添加 QQ 群聊与私聊、四组会话配置、账号目录动态刷新与乐观并发防覆盖。
- 支持每日早报 960px PNG「AniSignal 情报笺」卡片（自动识别容器内置中文字体，无字体自动降级纯文本）、图文混合推送、人格开场引导语、自定义模板与投递回执幂等防重发。
- 提供斜杠命令（`/情报会话`、`/情报帮助`、`/早报`、`/情报资讯`、`/商品`、`/修订`、`/展开`、`/情报订阅`、`/我的提醒`、`/聊点什么`、`/情报挑战`）与 5 个 Maisaka LLM 工具（`anisignal_query`、`anisignal_expand`、`anisignal_subscription`、`anisignal_reminder`、`anisignal_session_info`）。
- 接入 `maisaka.planner.before_request` 钩子：按会话授权动态裁剪工具列表，并注入近期通知索引与当前北京时间上下文。
