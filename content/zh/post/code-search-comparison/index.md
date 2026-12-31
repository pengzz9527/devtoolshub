---
title: "ripgrep vs fd vs fzf vs ast-grep：代码搜索与分析工具对比（2026）"
description: "对比 ripgrep、fd、fzf 和 ast-grep 四大终端代码搜索工具。功能、价格、性能与选型建议（2026）。"
date: 2026-12-31
tags: ["ripgrep", "fd", "fzf", "ast-grep", "CLI", "对比"]
categories: ["Developer Tools"]
toc: true
---

大多数开发者并不是在"挑一个搜索工具"，而是把它们叠起来用。本次对比的四款工具各自占着同一问题的不同层：**ripgrep** 找的是*内容*（跨文件正则），**fd** 找的是*文件名*（快速友好的 `find`），**fzf** 提供的是*交互层*（对任意列表做模糊排序），**ast-grep** 懂的是*语法*（AST 模式而非文本）。

简短答案（有 2026 年 12 月 GitHub 数据支撑）：**四者全部免费、单一二进制、持续维护，且互为补充。** **ripgrep（7.14 万 Stars、v16.0.0、2026 年 11 月）** 仍是 shell 内容搜索的默认工具。**fzf（8.51 万 Stars、v0.77.0 于 2026-12-26 发布）** 是四者中 Star 数最高的，也是你叠在其他三者之上的交互层。**fd（4.57 万 Stars、v10.5.2、2026 年 11 月）** 回答"文件在哪儿"最快。**ast-grep（1.73 万 Stars、0.51.4、2026 年 12 月）** 则是正则失效时的选择——结构性重构、重命名、语法感知的 Lint 规则。

本文使用截至 2026-12-31 的最新版本、实时 GitHub Stars 数、各项目官方 release notes，以及 ripgrep/fd 项目博客中公布的性能基准数据。

<!--more-->

## 快速对比表

| 特性 | ripgrep | fd | fzf | ast-grep |
|---------|---------|-----|-----|----------|
| **最新版本（2026 年 12 月）** | **16.0.0**（2026-11-22） | **v10.5.2**（2026-11-07） | **v0.77.0**（2026-12-26） | **0.51.4**（2026-12-12） |
| **解决的问题** | 内容搜索（正则） | 文件名搜索 | 交互式模糊选择 | 结构化（AST）搜索 + Lint + 重写 |
| **维护方** | Andrew (Burnt) Burnsushi | sharkdp + 社区（10.5.x 由 tmccombs 发布） | Junegunn Choi | ast-grep 组织（Rust，tree-sitter 支持） |
| **GitHub Stars** | ~7.14 万（`BurntSushi/ripgrep`） | ~4.57 万（`sharkdp/fd`） | **~8.51 万**（`junegunn/fzf`） | ~1.73 万（`ast-grep/ast-grep`） |
| **实现语言** | Rust | Rust | Go | Rust（tree-sitter 语法树） |
| **二进制** | 单一静态二进制 | 单一静态二进制 | 单一静态二进制 | 单一静态二进制（`sg`） |
| **平台** | macOS、Linux、Windows、BSD | macOS、Linux、Windows | macOS、Linux、Windows | macOS、Linux、Windows |
| **遵循 .gitignore** | ✅ 默认 | ✅ 默认 | ⚠️ 内置 walker，或从 `rg`/`fd` 管道输入 | ✅ 默认 |
| **交互式 TUI** | ❌（管道进 fzf） | ❌ | ⚡ 核心产品 | ❌（改用 LSP 服务 IDE） |
| **正则** | ✅（Rust + PCRE2 引擎） | ✅（文件名匹配） | ❌（仅模糊匹配） | ⚠️ 模式语法，非正则 |
| **AST / 语法感知** | ❌ | ❌ | ❌ | ⚡ 核心产品（80+ 语言） |
| **自动修复 / 重写** | ❌ | ❌ | ❌ | ✅ code actions、YAML 规则 |
| **许可证** | Apache-2.0 / Unlicense | Apache-2.0 | MIT | MIT |
| **价格** | 免费 | 免费 | 免费 | 免费 |

## 详细分析

### 1. ripgrep —— 内容搜索标准

ripgrep（`BurntSushi/ripgrep`，Rust，Apache-2.0/Unlicense）多年前就已在大多数机器上取代了 `grep -R`。**v16.0.0（2026-11-22）**——自 2024 年初 v14 以来第一个大版本——基本兑现了"以修复为主"的承诺，并带来三个真正好用的新参数：

- **`--in` / `--in0`**——把搜索目标限定在一个文件路径列表（换行或 NUL 分隔）上，而不是整个目录。适合你已把范围收敛到几百个文件的场景（如 `rg --in filelist.txt 'TODO'`），也让 rg 成了大仓库里 fzf 的天然后端。
- **`-G/--glob-not`**——取反 glob 的推荐写法（`rg -G '*.toml' pattern` 代替 `rg -g '!*.toml'`），比 `!` 写法更清晰、更少出错。
- **`RIPGREP_THREADS`**——新环境变量，用于设置并行搜索的默认线程池（命令行 `-j` 仍优先）。

16.0.0 里还有：`riscv64` 发布二进制重新加入，发布流水线现在覆盖约 30 个目标平台。v14（2023）已带来 PCRE2 支持、超链接输出与重写过的正则引擎——这些至今仍支撑着它的速度。

#### 优点
- **免费档中全仓库正则内容搜索最快** —— SIMD 加速的 Rust 引擎、并行文件遍历、聪明的默认值（开箱即跳过 `.gitignore`、隐藏文件和二进制文件）
- **16.0.0 新增的 `--in` 参数**让"只搜这 500 个文件"成为一等工作流，而不是 `find -exec` 式的变通
- **第一天就零配置** —— 装一个静态二进制即可在任何仓库直接用；默认引擎表达不了的正则可以切 PCRE2
- **稳定保守的发布节奏** —— 大版本约两年一次（13 → 14 → 16），针对 v14 写的脚本在 v16 上照跑

#### 缺点
- **只搜内容** —— 它回答"X 出现在哪"，不回答"有没有叫 X 的文件"（那是 fd 的活）
- **无交互模式** —— 管道进 fzf 不损失什么，但 rg 本身只是列表输出
- **默认按行处理** —— 多行/AST 需求需要 `-U`，或直接换 ast-grep
- **不能重写** —— 纯只读搜索；要跨仓库*修复*某个模式，得上 ast-grep 或 `sed`

### 2. fd —— 友好又快的 `find`

fd（`sharkdp/fd`，Rust，Apache-2.0）是 2026 年"按名字找文件"的默认答案。**v10.5.2（2026-11-07）** 是成熟 v10 系列上安静的小修复线：修复了 zsh 补全的无效语法、`--format` 管道输出改为写原始字节（不再替换成 U+FFFD），非 UTF-8 文件名可以原样进入下游工具、jemalloc 重新成为默认分配器、大小谓词解析加了整数溢出保护。发布切版已交给社区（10.5.x 由 tmccombs 操作），仓库在 2026-12-29 仍在推送。

让人记住它的是默认值：**不区分大小写、整词匹配、遵循 .gitignore、彩色输出** —— `fd 'README'` 不用思考就能找到 `README.md`，而 `find . -name 'README.md'` 要求你敲全名。

#### 优点
- **四者中默认行为最好** —— 不区分大小写 + 整词 + gitignore 感知，开箱即用；2017 年项目基准测得 fd 在千万级文件树上比 GNU `find` **快 2–3 倍**，v10.x 靠并行遍历保持领先
- **对脚本友好** —— `-0` NUL 输出、`--exec`/`--exec-batch` 直接在结果上执行命令、`--format` 模板自定义输出
- **一个小静态二进制**（Apache-2.0），macOS/Linux/Windows 一等公民支持，官方 `.deb` 包
- **`.fdignore` 文件** —— 在 `.gitignore` 之上叠加项目级忽略规则，专门对付 vendored 依赖

#### 缺点
- **只管文件名** —— 一旦需要内容，还得回到 rg
- **发布节奏刻意慢** —— v10.5.x 纯修 bug，功能按季度批量来，不周更
- **无交互层** —— 想选择就 `fd | fzf`
- **Windows 构建打磨滞后** —— 路径 verbatim 怪癖（UNC、`\\?\` 前缀）在 10.5.1 之前反复修

### 3. fzf —— 万物皆可接入的交互层

fzf（`junegunn/fzf`，Go，MIT）是本次对比中 Star 数最高的工具，**~8.51 万**，而 **v0.77.0 于 2026-12-26 发布——距离本文写作仅四天。** 0.76/0.77 这个窗口是 fzf 一年来功能最密集的阶段：

- **`--preview2` / `--preview2-window`（0.77.0）** —— 在第一个预览窗旁开第二个。`git ls-files | fzf --preview 'git log --oneline {}' --preview2 'cat {}' --preview2-window 30%` 一次看到文件列表、提交历史和内容——一个穷人版 IDE。
- **`restore-excluded`（0.77.0）** —— `CTRL-Z` 撤销多选流程里的排除（Bash 4+ 的 `CTRL-R`、Fish 的 `CTRL-_`）；以前排除不可逆。
- **高亮背景色**（`hl-bg`、`current-hl-bg`、`selected-hl-bg`）—— 高亮子串有自己的背景色，叠加在 ANSI 颜色之上。
- **`toggle-zoom`（0.76.0）** —— `alt-z` 在 `--height` 区域与全屏之间切换，不丢位置。
- **安全加固** —— `fzf-tmux` 与 `fzf-preview.sh` 加固，wait groups 让 `reload`/`preview` 更新不再竞态。

fzf 的核心模型自 2015 年没变：它是对 stdin 做模糊过滤。变的是它能*展示*多少工作流——两个预览窗、幽灵文本占位（0.61）、以及 0.5x 起遵循 `.gitignore` 的内置文件 walker，让 fzf 稳稳站在"模糊查找器"和"终端工作台"之间。

#### 优点
- **一切工具的交互层** —— `rg` / `fd` / `git branch` / `ps -ef` 都能变成可导航的菜单；2026 年 Unix 上事实标准的 TUI 选择体验
- **百万行级毫秒过滤** —— 项目 hyperfine 基准（随版本一起发布）在 ~550 万行 / ~897MB 输入上跑 `--filter`，top 30 毫秒级返回
- **滚动式活跃发布** —— v0.77.0 于 2026-12-26 发布；近 12 个月 0.7x 线已发约 10 个版本
- **MIT、单一 Go 二进制、零依赖** —— 任何机器都能装，包括跑不了 Rust/Node 工具链的机器

#### 缺点
- **它自己不搜索** —— 模糊排序的是你喂给它的*列表*；价值来自管道（配 rg/fd 或内置 walker）
- **模糊 ≠ 正则** —— 需要精确模式语义时 fzf 的匹配模型可能排错序；用 `--exact` 或把模式交给 rg
- **无 Windows 原生 TUI 文化** —— 能在 Windows 上跑，但社区、集成与 shell 键位（Bash/Zsh/Fish/Nushell）都是 Unix 优先
- **预览命令是 shell 片段** —— `--preview`/`--preview2` 执行任意命令；对不受信输入列表跑 fzf 时这是一处注入面

### 4. ast-grep —— 懂你代码的搜索

ast-grep（`ast-grep/ast-grep`，二进制 `sg`，Rust + tree-sitter，MIT）解决的是正则失效的时刻："重命名这个*函数*，但不要动字符串字面量和注释里提到的它。" 以 **~1.73 万 Stars** 计，它是四者中最年轻的生态，而 **0.51.x 线（2026-10 → 2026-12）** 正把它磨成生产级 Lint/重写工具：

- **0.51.0（2026-10-15）** —— 安全策略修订、WASM lint 修复、`--update-all` 写失败时保留原文件
- **0.51.1–0.51.2** —— 配置开始拒绝未知顶层键（schema 更严格）、LSP 列号改为 UTF-16 code units、`sg test` 在零测试时判失败
- **0.51.3** —— **内置 `sg outline` 规则**可从项目配置加载（项目级符号大纲，把 LSP 的"转到符号"搬进终端）；npm 包要求 Node 20+
- **0.51.4（2026-12-12）** —— 修复 Go 多名字 const 与 Python 普通 import 的 outline、`sg update` 嵌套快照目录、放宽规则文件节点上限

底层：基于 tree-sitter 的 AST 模式匹配，支持 **80+ 语言**（2025 年的 0.39 线新增 Nix 与 Solidity），YAML 规则 + 自动修复，LSP 服务 IDE 集成（VS Code、Neovim），`sg scan` 支持 CI 全仓检查。

#### 优点
- **对比中唯一的语法感知工具** —— 模式是 AST 同构；`sg r -p 'console.log($X)' -u` 重写所有 `console.log` 调用，而不动注释和字符串里的 "console.log"
- **仓库级重写安全且可审** —— YAML 规则 + CI 里 `sg scan --json`，`sg test` 快照测试锁定期望输出
- **LSP 服务 + IDE 集成** —— 同一套规则引擎驱动编辑器 code actions；规则写一次，终端和 IDE 通吃
- **单一静态二进制、MIT、零配置起步** —— `sg p 'pattern'` 立即可用；0.51.4 的更严格配置校验能提前抓出拼写错误

#### 缺点
- **tree-sitter 解析成本** —— AST 匹配是逐文件解析；超大 monorepo 上全量 `sg scan` 比 `rg` 扫同一棵树慢（你用 I/O 型搜索换了计算型解析）
- **模式语法有学习曲线** —— 元变量（`$X`）、strictness 级别、YAML 规则结构，都需要一个周末熟悉
- **四者中社区最小**（~1.7 万 Stars）—— 示例规则与第三方集成不如 rg/fzf 生态多
- **语言覆盖跟随 tree-sitter** —— 冷门或新语言要等 tree-sitter 出语法

## 价格对比

四者全部免费、单一二进制、免账号开源——价格对比主要在许可证姿态与安装渠道上。

| 成本维度 | ripgrep | fd | fzf | ast-grep |
|----------------|---------|----|----|----------|
| **许可证** | Apache-2.0 / Unlicense | Apache-2.0 | MIT | MIT |
| **免费层** | 100% 功能 | 100% 功能 | 100% 功能 | 100% 功能 |
| **付费层** | 无 | 无 | 无 | 无 |
| **安装渠道** | pkg、apt、brew、scoop、cargo | pkg、apt、brew、scoop、`.deb` | pkg、apt、brew、scoop、npm | npm、pip、cargo、brew、scoop |
| **隐藏成本** | 无 | 无 | 无 | 无 |
| **需要账号** | ❌ | ❌ | ❌ | ❌ |
| **商用** | 允许（各许可证均允许） | 允许 | 允许 | 允许 |

唯一的真实成本是运维：多四个二进制进 `$PATH`，多四个工具要更新。四者都提供签名的静态二进制，一次 `brew update`（或发行版包更新）全盖住。

## 性能基准

以下是已公布的数字，而非单一实验室的对决——每个项目都有自己的基准，且四者本就不在*同一*工作负载上竞争：

| 工作负载 | 公布数字 | 来源 |
|----------|------------------|--------|
| 全仓库正则内容搜索 | ripgrep ≈ **比 `grep -R` 快 5 倍**、**比 ag 快 ~1.5 倍** | BurntSushi 的 ripgrep 项目博客（2016）；v16.0.0（2026-11）又加了"小幅性能改进" |
| 千万文件树上的文件名搜索 | fd ≈ **比 GNU `find` 快 2–3 倍**，并行遍历 | sharkdp/fd 项目基准（2017）；v10.x 保持领先 |
| 模糊过滤 550 万行（~897MB stdin） | top 30 排序**毫秒级**返回 | fzf `hyperfine` 基准套件，随每个版本运行 |
| AST 搜索 + 自动修复，全仓 | **无公开对决** —— tree-sitter 解析速率（每秒百万节点、多核）是实际上限；同棵树 `sg scan` 比 `rg` 慢，但*精度*更高 | ast-grep 项目文档（0.51.x） |

如何读这张表：

- **数字只在各自工作负载内部排序，跨负载不可比。** rg 赢内容，fd 赢文件名，fzf 赢*交互排序*，ast-grep 赢*语法精度*。没有人四题全对。
- **2016–2017 年的基准数字方向性上依然成立** —— 新 CPU 缩小了绝对差距，但相对排名（SIMD 并行 Rust > 单线程 C 的 `grep`；并行 walker > `find`）没有翻转。
- **ast-grep 的"比 rg 慢"是正确性的代价** —— 你跑的是解析器，不是字节扫描器。千万行 monorepo 上会明显，普通仓库上两者都是亚秒级。
- **fzf 的延迟是 UI 受限而非 CPU 受限** —— 500 万行的模糊 pass 本身很快，你实际感受到的是渲染速度——所以 0.74+ 带来同步更新渲染与 10–23% 的终端输出削减。

## 选型建议

- **要在代码库里找文本** → **ripgrep 16。** 7.14 万 Star 的默认选择不是没原因的。16.0.0 新增：`--in`（只搜这份文件清单）与 `RIPGREP_THREADS`（钉住线程池）。
- **要按名字找文件** → **fd.** 该类默认行为最好（不区分大小写、整词、gitignore 感知），大树上比 `find` 快 2–3 倍，`-0 | rg` / `| fzf` 让它成为你所有管道的头。
- **要交互层——从任何列表里挑东西** → **fzf 0.77.** 新的 `--preview2` + `toggle-zoom` + `restore-excluded` 让它成为真正的小型工作台：文件列表、提交历史、内容，一个键位距离。
- **正则失效、语法开始重要**（重命名、调用点迁移、结构化 Lint、CI 级自动修复）→ **ast-grep 0.51.** 对比中唯一的 AST 感知工具；0.51.x 的 `sg outline`、更严格的配置与 LSP 让它第一次达到生产级。
- **搭 2026 默认组合** → `fd`（文件）+ `rg`（内容）+ `fzf`（选择，`CTRL-T` / `CTRL-R` 键位）+ `sg`（CI 里的结构化规则）。四者全免费、全单一静态二进制、全在活跃更新——fzf 在本文写作前四天刚发版。

一句话：**rg 搜内容，fd 找文件，fzf 做交互，ast-grep 懂语法。** 四个都装上，各干各层的活。

## 参考资料

- GitHub API Stars/发布数据（2026-12-31 核实）：`BurntSushi/ripgrep` 71,405 · `sharkdp/fd` 45,689 · `junegunn/fzf` 85,135 · `ast-grep/ast-grep` 17,285 — https://api.github.com/repos/{owner}/{repo}
- ripgrep v16.0.0 release notes（`--in`/`--in0`、`-G/--glob-not`、`RIPGREP_THREADS`、riscv64 二进制，发布于 2026-11-22）：https://github.com/BurntSushi/ripgrep/releases/tag/16.0.0 · 完整 changelog：https://ripgrep.dev/changelog
- ripgrep 速度基准（≈5× vs `grep -R`、≈1.5× vs ag）：https://blog.burntsushi.net/ripgrep/（项目博客，2016）
- fd v10.5.2 release notes（`--format` 管道原始字节修复、zsh 补全修复、jemalloc 默认，发布于 2026-11-07）：https://github.com/sharkdp/fd/releases/tag/v10.5.2
- fd vs `find` 基准（千万文件树上 ≈2–3×）：https://github.com/sharkdp/fd（README）
- fzf v0.77.0 release notes（`--preview2`、`restore-excluded`、高亮背景色，发布于 2026-12-26；v0.76.0 `toggle-zoom`，2026-12-14）：https://github.com/junegunn/fzf/releases/tag/v0.77.0
- fzf 基准套件（~550 万行 / ~897MB 输入的 hyperfine）：https://github.com/junegunn/fzf（benchmark 文档）
- ast-grep 0.51.4 release notes（outline 修复、更严配置，发布于 2026-12-12；0.51.x 线 2026-10 → 2026-12；0.39 线新增 Nix/Solidity）：https://github.com/ast-grep/ast-grep/releases · https://ast-grep.github.io/
- 许可证：ripgrep Apache-2.0/Unlicense · fd Apache-2.0 · fzf MIT · ast-grep MIT（GitHub API license 字段，2026-12-31 核实）

---

*Last updated: 2026年12月31日*
