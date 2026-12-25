# 六仓核查清单

2026-12-25 复核 · [返回安装准备](README.md#安装准备)

本次在 Ubuntu 22.04.5、Bash 5.1.16、Git 2.56.1 下，按 README 从头执行 13 段 Bash 示例。工作目录与临时安装路径均含空格。六次克隆均按完整提交检出，五个自检脚本共 22 项通过，六个离线示例输出符合下列记录。34 项技能共 83 个文件，逐目录 diff 无差异，PyYAML 校验 34 个技能头通过，Node.js 24.22.3 模板语法检查通过。六次重复安装均被拒绝。另用临时样例确认，第二项遇到悬空同名链接时第一项也不会被复制，开启 nullglob 后空技能目录返回失败。

## 2026-12-24 原核查记录

以下保留当时的命令和结果。当前安装请使用 README 中固定提交的命令。

每行仓库链接均用 `curl -Ls -o /dev/null -w "%{http_code} %{url_effective}"` 加该 URL 检查，最终 URL 与原链接一致。用 `gh api repos/wlkerwong-boop/仓库名` 核对 full_name、visibility、html_url 和 default_branch，均为该账号的公开仓库。提交取自 `git rev-parse HEAD`，分支用 `git branch --show-current` 复核。六仓与索引的 LICENSE 首行均为 MIT License。

| 仓库 | 链接与归属 | 默认分支 · 提交 | 技能 / 复制文件 | bash validate.sh 通过 / 失败 |
|---|---|---|---|---|
| [china-web-deployment](https://github.com/wlkerwong-boop/china-web-deployment) | 通过 200 | main · 531ffd7 | 3 / 32 | 5 / 0 |
| [china-network-diagnostics](https://github.com/wlkerwong-boop/china-network-diagnostics) | 通过 200 | main · bed02f3 | 1 / 2 | 3 / 0 |
| [china-router-kit](https://github.com/wlkerwong-boop/china-router-kit) | 通过 200 | main · 0676f70 | 1 / 7 | 3 / 0 |
| [family-ai-skills](https://github.com/wlkerwong-boop/family-ai-skills) | 通过 200 | main · 5bd0897 | 20 / 32 | 无脚本，另查文件 |
| [lifeos-media-pack](https://github.com/wlkerwong-boop/lifeos-media-pack) | 通过 200 | master · 64dbd4d | 7 / 7 | 7 / 0 |
| [hermes-desktop-plugins](https://github.com/wlkerwong-boop/hermes-desktop-plugins) | 通过 200 | main · 3ee944e | 2 / 3 | 4 / 0 |

在 Ubuntu 22.04.5 下逐仓使用新克隆、空目标和独立 Bash 执行链接中的安装段及离线示例。每次 `cp -R skills/* "$dest/"` 后逐目录 `diff -r` 无差异，输出「安装核对通过」。六次在同一目标重跑安装函数均报「已有同名技能」并停止。另用 PyYAML 读取全部 34 个 `SKILL.md` 的 YAML 头，核对 name 等于目录名且 description 非空。五个脚本在克隆根运行，社媒脚本检查技能头和长度，其余四个还检查引用和敏感信息模式。

**已修复**　原通用说明缺少逐包克隆、运行目录、依赖、示例与成功标志，现补齐并增加重名保护。以下每节链接包含可直接执行的完整命令。

**未核实**　未配置 Claude Code、Hermes 或 WorkBuddy 及模型服务，无法确认客户端发现、鉴权、对话输出或收费条件。运行时最低版本未核实。未绑卡或开通付费。

## [china-web-deployment](README.md#china-web-deployment)

- **通过**　`git clone https://github.com/wlkerwong-boop/china-web-deployment.git` 后进入 `china-web-deployment/`，`bash validate.sh` 成功。32 篇 Markdown 含 3 个入口和 29 篇参考笔记。自检提示 1 条，已核对为业务目录排除示例。
- **通过**　`head -n 7 "$dest/chinese-web-deployment/references/deployment-checklist.md"`，输出含「Chinese Deployment Checklist」。
- **已修复**　明确 chinese-web-deployment 目录名与云端前提。
- **未核实**　云账号、项目与部署授权缺失，实际备案、迁移和证书签发。

## [china-network-diagnostics](README.md#china-network-diagnostics)

- **通过**　`git clone https://github.com/wlkerwong-boop/china-network-diagnostics.git` 后进入 `china-network-diagnostics/`，`bash validate.sh` 成功。
- **通过**　`probe="$dest/china-network-diagnostics/scripts/vpn-probe.sh"`，再执行 `bash -n "$probe" && echo "探针语法通过"`，输出含「探针语法通过」。
- **已修复**　补齐探针相对路径、macOS 工具与代理类型。
- **未核实**　缺 macOS 和可用代理，真实请求与出口 IP。Ubuntu 无参执行 `env -i PATH=/usr/bin:/bin:/usr/sbin:/sbin bash "$probe"` 报 `scutil: command not found`，退出 1。

## [china-router-kit](README.md#china-router-kit)

- **通过**　`git clone https://github.com/wlkerwong-boop/china-router-kit.git` 后进入 `china-router-kit/`，`bash validate.sh` 成功。
- **通过**　`head -n 7 "$dest/china-router-ready/references/acceptance-and-delivery.md"`，输出含「验收清单与"交付四件套"」。
- **已修复**　明确 china-router-ready 目录和价格日期。
- **未核实**　缺对应设备和固件，刷机、旁路由及现场验收。

## [family-ai-skills](README.md#family-ai-skills)

- **通过**　`git clone https://github.com/wlkerwong-boop/family-ai-skills.git` 后进入 `family-ai-skills/`，`test -s docs/02-提示词速查卡.md` 成功。执行 `find skills -name SKILL.md | wc -l` 计数为 20，速查卡含 12 个编号小节。试跑 bash validate.sh 报 No such file or directory。
- **通过**　`head -n 7 "$dest/socratic-interview/SKILL.md"`，再执行 `sed -n '9,22p' docs/02-提示词速查卡.md`，输出含「苏格拉底六问、第一条提示词和“先问我 3 个问题”」。
- **已修复**　补齐免装入口与独立文件检查，区分 docs 和技能安装位置。
- **未核实**　缺已配置助手，实际对话。缺 macOS 字体和 Chrome，配图与打印未核实。

## [lifeos-media-pack](README.md#lifeos-media-pack)

- **通过**　`git clone https://github.com/wlkerwong-boop/lifeos-media-pack.git` 后进入 `lifeos-media-pack/`，`bash validate.sh` 成功。
- **通过**　`sed -n '9,18p' "$dest/building-voice-base/SKILL.md"`，输出含「Step 0. 建工作区、about-me.md、voice.md、paths.md」。
- **已修复**　标出 master、三件套和至少 3 篇样本的要求。
- **未核实**　缺助手、本人样本和 macOS Chrome，自动建档、内容生成及 PDF 导出。

## [hermes-desktop-plugins](README.md#hermes-desktop-plugins)

- **通过**　`git clone https://github.com/wlkerwong-boop/hermes-desktop-plugins.git` 后进入 `hermes-desktop-plugins/`，`bash validate.sh` 成功。
- **通过**　`plugin="$dest/hermes-desktop-plugins/templates/plugin.js"`，再执行 `grep 'const ID' "$plugin"`，输出含「const ID = 'my-plugin'」。Node.js 24.22.3 执行 `node --input-type=module --check < "$plugin"` 退出 0，无输出。
- **已修复**　区分技能目录、插件目录及模板 ID。
- **未核实**　缺 Hermes 桌面宿主，插件加载、面板和状态栏交互。
