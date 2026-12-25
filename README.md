# 中文 Agent Skills 合集

选一个包，先做[安装准备](#安装准备)，再点表中安装方式跳到对应步骤。每包都能离线查看实际材料。核查范围、命令输出和限制见[核查清单](AUDIT.md)。

| 仓库 | 用途 | 安装方式与技能数 | 核查状态（2026-12-25） |
|---|---|---|---|
| [china-web-deployment](https://github.com/wlkerwong-boop/china-web-deployment) | 备案、DNS、迁移、证书与上线验收 | [Git 复制 3 项](#china-web-deployment) | 安装、读取上线清单通过，现场操作未核实 |
| [china-network-diagnostics](https://github.com/wlkerwong-boop/china-network-diagnostics) | macOS 系统代理与命令行连通性诊断 | [Git 复制 1 项](#china-network-diagnostics) | 安装、探针语法通过，现场操作未核实 |
| [china-router-kit](https://github.com/wlkerwong-boop/china-router-kit) | 设备选型、刷机准备、旁路由与交付 | [Git 复制 1 项](#china-router-kit) | 安装、读取验收清单通过，现场操作未核实 |
| [family-ai-skills](https://github.com/wlkerwong-boop/family-ai-skills) | 家庭访谈、决策与复盘 | [Git 复制 20 项或免装读卡](#family-ai-skills) | 安装、读取速查卡通过，助手运行未核实 |
| [lifeos-media-pack](https://github.com/wlkerwong-boop/lifeos-media-pack) | 声音基座、选题、成稿、发布自查与复盘 | [Git 复制 7 项](#lifeos-media-pack) | 安装、读取工作区说明通过，助手运行未核实 |
| [hermes-desktop-plugins](https://github.com/wlkerwong-boop/hermes-desktop-plugins) | 桌面插件模板与应用运维 | [Git 复制 2 项](#hermes-desktop-plugins) | 安装、模板检查通过，助手运行未核实 |

## 安装准备

以下命令用 Bash。实测 Ubuntu 22.04.5、Bash 5.1.16、Git 2.56.1 和系统常用工具（含 grep、sed、awk、find、sort、diff 和 coreutils）。克隆需能访问 GitHub。六包提供 Markdown 技能，复制及离线示例无需装 npm 或 pip 包、设置业务环境变量、提供 API Key 或绑卡。最低版本未核实。

在空的可写目录打开 Bash，先整段运行一次。默认安装到六仓 README 均列出的 Claude Code 个人技能目录。只想试读可将第一行换成 `dest=$(mktemp -d)`。命令中的变量和函数仅在当前 Shell 有效。

```bash
dest="$HOME/.claude/skills"
work="$PWD"
install_pack() (
  test -n "$dest" || exit 1
  test -d skills || exit 1
  sources=(skills/*)
  test "${#sources[@]}" -gt 0 || exit 1
  mkdir -p "$dest" || exit 1
  for src in "${sources[@]}"; do
    test -s "$src/SKILL.md" || exit 1
    target="$dest/${src##*/}"
    if test -e "$target" || test -L "$target"; then
      echo "已有同名技能 $target" >&2
      exit 1
    fi
  done
  for src in "${sources[@]}"; do
    target="$dest/${src##*/}"
    mkdir "$target" || exit 1
    cp -R "$src/." "$target/" || exit 1
    diff -r "$src" "$target" || exit 1
  done
  echo "安装核对通过"
)
```

以下命令先克隆，再检出核查过的完整提交，最后才运行包内脚本或复制技能。检出失败时请停止，核对提交和来源。更新时需重新审阅脚本和技能内容。使用 Bash 默认通配设置，在同一个终端按顺序安装，避免同时写入同一目标。若复制中断，先核对并移走该次新建的残缺目录。

每包按顺序执行两段，看到「安装核对通过」再做示例。若克隆目录已存在，请换空目录重新准备。遇到同名技能，先备份并移走旧目录或改用空目标。若提示 `install_pack: command not found`，在同一 Bash 重跑准备段。

要让助手调用，需已安装并配置好支持技能的客户端和模型访问。在 Claude Code 新会话中按 `SKILL.md` 的描述提出需求。若未识别，检查 `$dest/<技能名>/SKILL.md` 是否多套了一层。客户端版本、认证方式、模型费用和实际触发均**未核实**。Hermes、WorkBuddy 等客户端的加载兼容性也未核实。

## china-web-deployment

**前置条件**　只读清单无需服务器。实际按该清单迁移涉及实名阿里云账号、Vercel 账号与 API token、已构建并推送的项目。

**安装**　完成[安装准备](#安装准备)后执行。

```bash
cd "$work" &&
git clone --no-checkout https://github.com/wlkerwong-boop/china-web-deployment.git &&
cd "$work/china-web-deployment" &&
git checkout --detach 531ffd7b5e36c08f37627711ac31be14083f4281 &&
bash validate.sh &&
install_pack
```

**配置与用法**　无需配置。打开清单，先核对 Prerequisites 下的账号和构建条件。

**离线最小示例**

```bash
head -n 7 "$dest/chinese-web-deployment/references/deployment-checklist.md"
```

**成功标志**　输出包含 Chinese Deployment Checklist。

**助手示例（未核实）**　「请按 chinese-web-deployment 列出从 Vercel 迁移前要确认的三项条件，只列清单。」

**排查**　找不到文件时注意目录是 `chinese-web-deployment`。自检的 `scripts/api-service-server` 是部署笔记中排除的业务目录，包内无需补装。

**未核实**　云账号、项目与部署授权缺失，实际备案、迁移和证书签发。

## china-network-diagnostics

**前置条件**　离线检查只需 Bash。联网探针需要 macOS 的 `scutil`、`awk`、`grep`、`curl` 和本机 HTTP 代理。

**安装**　完成[安装准备](#安装准备)后执行。

```bash
cd "$work" &&
git clone --no-checkout https://github.com/wlkerwong-boop/china-network-diagnostics.git &&
cd "$work/china-network-diagnostics" &&
git checkout --detach bed02f3b7b4bb20eb2ea7ee050da0f6f45359f63 &&
bash validate.sh &&
install_pack
```

**配置与用法**　离线无需配置。联网时确认客户端已连接，脚本默认从系统设置读取 HTTP 端口，连接地址固定为 `127.0.0.1`。

**离线最小示例**

```bash
probe="$dest/china-network-diagnostics/scripts/vpn-probe.sh" &&
bash -n "$probe" && echo "探针语法通过"
```

**成功标志**　输出包含 探针语法通过。

**助手示例（未核实）**　「请用 china-network-diagnostics 解释为什么浏览器能打开网页，终端却超时。」

**排查**　`scutil: command not found` 时检查是否在 macOS。未检测到端口时确认客户端提供 HTTP 端口，SOCKS 端口不能直接代替。

可选联网命令（在上述示例后运行，未核实）为 `env -i PATH=/usr/bin:/bin:/usr/sbin:/sbin bash "$probe"`。这样可避免继承终端的 HTTPS_PROXY、ALL_PROXY 和 NO_PROXY 等变量，系统级路由和 curl 配置仍可能影响结果。脚本会请求 Google、YouTube、GitHub 和 myip.ipip.net。逐站查看 HTTP 状态与耗时，000 表示未取得 HTTP 响应，不能只看脚本退出码。

**未核实**　缺 macOS 和可用代理，真实请求与出口 IP。

## china-router-kit

**前置条件**　读清单无需硬件。选型表 `device-shortlist-2026-09.md` 的二手价格为 2026 年 9 月参考值，现价未核实。

**安装**　完成[安装准备](#安装准备)后执行。

```bash
cd "$work" &&
git clone --no-checkout https://github.com/wlkerwong-boop/china-router-kit.git &&
cd "$work/china-router-kit" &&
git checkout --detach 0676f70d7b0a840f1d8dd96d0714407c8148011a &&
bash validate.sh &&
install_pack
```

**配置与用法**　无需配置。按清单先记录后台能否打开、密码是否已修改，再区分设备和终端的联网结果。

**离线最小示例**

```bash
head -n 7 "$dest/china-router-ready/references/acceptance-and-delivery.md"
```

**成功标志**　输出包含 验收清单与"交付四件套"。

**助手示例（未核实）**　「请用 china-router-ready 给我一张交付前验收表，区分设备和终端。」

**排查**　找不到清单时检查目录 `china-router-ready`。刷机前核对硬件分支、存储类型与固件版本。

**未核实**　缺对应设备和固件，刷机、旁路由及现场验收。

## family-ai-skills

**前置条件**　只读卡片可直接在仓库中打开 `docs/02-提示词速查卡.md`，跳过安装。完整安装按下方操作。

**安装**　完成[安装准备](#安装准备)后执行。

```bash
cd "$work" &&
git clone --no-checkout https://github.com/wlkerwong-boop/family-ai-skills.git &&
cd "$work/family-ai-skills" &&
git checkout --detach 5bd089792443a1f54e020a30d78ea2c5065262e4 &&
test -s docs/02-提示词速查卡.md &&
test "$(find skills -name SKILL.md | wc -l)" -eq 20 &&
install_pack
```

**配置与用法**　无需配置。先读 `docs/01-三条红线卡片.md`。把第一段的【…】换成「晚饭后总为写作业吵架」，复制整段到已有助手。

**离线最小示例**

```bash
head -n 7 "$dest/socratic-interview/SKILL.md" &&
sed -n '9,22p' docs/02-提示词速查卡.md
```

**成功标志**　输出包含 苏格拉底六问、第一条提示词和「先问我 3 个问题」。

**助手示例（未核实）**　「请用 socratic-interview 帮我理清孩子晚饭后拖延作业的问题，每次问一个问题。」

**排查**　本包没有 `validate.sh`。卡片留在克隆目录的 `docs/` 下，技能目录仅包含技能及随附文件。

可选配图脚本 `overlay_labels.py` 依赖 Python 3、Pillow、NumPy、spec.json 和 macOS 字体。`verify_print_deliverable.sh` 使用 macOS Chrome、Python 3，提取文字需 pdftotext 或 pypdf。这两条扩展流程未核实。

**未核实**　缺已配置助手，实际对话。

## lifeos-media-pack

**前置条件**　使用默认分支 `master`。真实建档需可读写工作区、支持访谈和文件操作的助手及至少 3 篇本人样本。

**安装**　完成[安装准备](#安装准备)后执行。

```bash
cd "$work" &&
git clone --no-checkout https://github.com/wlkerwong-boop/lifeos-media-pack.git &&
cd "$work/lifeos-media-pack" &&
git checkout --detach 64dbd4d0c75f2da8fa104690b4c67f5b6c6fea63 &&
bash validate.sh &&
install_pack
```

**配置与用法**　先阅读下方输出。首次对助手说「帮我建声音基座」，确认默认工作区 `~/media-hub/` 和成稿、草稿、复盘目录。按访谈生成身份档案 `about-me.md`、声线 `voice.md`、路径表 `paths.md`。

**离线最小示例**

```bash
sed -n '9,18p' "$dest/building-voice-base/SKILL.md"
```

**成功标志**　输出包含 Step 0. 建工作区、about-me.md、voice.md、paths.md。

**助手示例（未核实）**　「帮我建声音基座，先确认工作区和样本目录。」

**排查**　缺少三件套时先运行 `building-voice-base`，检查工作区权限和样本数量。可选的 `tools/md2pdf.py` 另需 Python 3 和脚本指定路径的 macOS Chrome。

**未核实**　缺助手、本人样本和 macOS Chrome，自动建档、内容生成及 PDF 导出。

## hermes-desktop-plugins

**前置条件**　查看模板只需文本工具。可选语法检查用 Node.js 24.22.3。加载需要支持桌面插件的 Hermes，SDK 和 React 由宿主解析。

**安装**　完成[安装准备](#安装准备)后执行。

```bash
cd "$work" &&
git clone --no-checkout https://github.com/wlkerwong-boop/hermes-desktop-plugins.git &&
cd "$work/hermes-desktop-plugins" &&
git checkout --detach 3ee944e2b1db272d7602d7335ef46d60bdcfc7ae &&
bash validate.sh &&
install_pack
```

**配置与用法**　预览无需配置。实际加载时在桌面设置确认当前配置的插件目录，在其中新建 `my-plugin/`，把模板复制为 `my-plugin/plugin.js`，用命令面板执行 `Reload desktop plugins`。

**离线最小示例**

```bash
plugin="$dest/hermes-desktop-plugins/templates/plugin.js" &&
grep 'const ID' "$plugin"
```

**成功标志**　输出包含 const ID = 'my-plugin'。

**助手示例（未核实）**　「请按 hermes-desktop-plugins 解释 my-plugin 模板注册的两个界面组件。」

**排查**　目录名需与 ID 一致。默认插件目录是 `~/.hermes/desktop-plugins/`，命名配置需核对当前目录。直接执行 JS 可能缺宿主模块。

可选语法检查（接上段）运行 `node --input-type=module --check < "$plugin"`，成功时无输出、退出码为 0。

**未核实**　缺 Hermes 桌面宿主，插件加载、面板和状态栏交互。

## 许可证

本索引和六个技能包均以 MIT 发布。
