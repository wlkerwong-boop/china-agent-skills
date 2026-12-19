# 中文 Agent Skills 合集

给 AI 助手（Claude Code、Hermes、WorkBuddy 等支持 Agent Skills 的工具）用的中文技能包合集。每一包都来自真实项目与真实事故复盘，不是翻译搬运：国内网站上线踩过的备案与证书坑、网络「开着≠连着」的误判、给朋友配路由器的验收清单……写成技能后，助手照着做就能少走弯路。

## 六个技能包

| 技能包 | 内容 | 适合谁 |
|---|---|---|
| [china-web-deployment](https://github.com/wlkerwong-boop/china-web-deployment) | 国内网站上线实战：域名备案、DNS、阿里云轻量服务器、Vercel→自建迁移、SSL 多证书、安全部署纪律（3 技能 32 篇事故复盘） | 在国内上线网站的独立开发者 |
| [china-network-diagnostics](https://github.com/wlkerwong-boop/china-network-diagnostics) | 国内网络连通性诊断（macOS）：程序开着≠已连接、命令行≠浏览器、走代理端口实测法，含一键探针脚本 | 排查「明明开着却连不上」的人 |
| [china-router-kit](https://github.com/wlkerwong-boop/china-router-kit) | 网络就位准备包：100 元内可刷机路由器选型、OpenWrt/ImmortalWrt 刷机流程、旁路由配置、交付前验收清单 | 给自己/朋友配网络设备的人 |
| [family-ai-skills](https://github.com/wlkerwong-boop/family-ai-skills) | 家庭 AI 技能包：20 个技能 + 提示词速查卡 + 三条红线，给不懂技术的中国家长 | 想用 AI 帮孩子学习与家庭生活的家长 |
| [lifeos-media-pack](https://github.com/wlkerwong-boop/lifeos-media-pack) | 中文社媒内容闭环：声音基座→选题→成稿→口播/图卡→发布前自查→周复盘（公众号/视频号/小红书） | 做中文自媒体的创作者 |
| [hermes-desktop-plugins](https://github.com/wlkerwong-boop/hermes-desktop-plugins) | Hermes 桌面端插件开发与运维：从零写插件、最小模板、安装/更新/排障 | Hermes 桌面端用户与插件作者 |

## 怎么用

每个技能包仓库里都有安装指南（`安装指南.html` 或 README 说明）。通用做法：把仓库 `skills/` 目录拷进你的 agent 技能目录，重启助手即可。每个包带 `validate.sh` 可自检完整性。

## 许可证

各技能包均为 MIT。本合集页同样以 MIT 发布，欢迎提 Issue 补充你踩过的坑——真实事故复盘是这套东西最值钱的部分。
