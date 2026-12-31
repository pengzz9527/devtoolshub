---
title: "ripgrep vs fd vs fzf vs ast-grep: Code Search & Analysis Tools (2026)"
description: "Compare ripgrep, fd, fzf, and ast-grep — the four pillars of terminal code search. Features, pricing, performance, and which stack to build in 2026."
date: 2026-12-31
tags: ["ripgrep", "fd", "fzf", "ast-grep", "CLI", "Comparison"]
categories: ["Developer Tools"]
toc: true
---

Most developers don't "pick one search tool" — they stack them. The four tools in this comparison own four different layers of the same problem: **ripgrep** finds *content* (regex across files), **fd** finds *filenames* (fast, friendly `find`), **fzf** provides the *interactive layer* (fuzzy ranking of any list), and **ast-grep** understands *syntax* (AST patterns instead of text).

The short answer, backed by December 2026 GitHub data: **all four are free, single-binary, actively maintained, and complementary.** **ripgrep (71.4K stars, v16.0.0, Nov 2026)** remains the default content-search tool of the shell. **fzf (85.1K stars, v0.77.0 released 2026-12-26)** is the most-starred of the four and the interactive layer you bolt on top of the other three. **fd (45.7K stars, v10.5.2, Nov 2026)** is the fastest way to answer "which file is it?". **ast-grep (17.3K stars, 0.51.4, Dec 2026)** is the pick when regex hits its wall — structural refactors, renames, and lint rules that respect syntax.

This comparison uses versions current as of 2026-12-31, live GitHub star counts, each project's release notes, and the published speed benchmarks from the ripgrep/fd project blogs.

<!--more-->

## Quick Comparison Table

| Feature | ripgrep | fd | fzf | ast-grep |
|---------|---------|-----|-----|----------|
| **Latest Version (Dec 2026)** | **16.0.0** (2026-11-22) | **v10.5.2** (2026-11-07) | **v0.77.0** (2026-12-26) | **0.51.4** (2026-12-12) |
| **Solves** | Content search (regex) | Filename search | Interactive fuzzy selection | Structural (AST) search + lint + rewrite |
| **Maintained By** | Andrew (Burnt) Burnsushi | sharkdp + community (10.5.x cut by tmccombs) | Junegunn Choi | ast-grep org (Rust, tree-sitter backed) |
| **GitHub Stars** | ~71.4K (`BurntSushi/ripgrep`) | ~45.7K (`sharkdp/fd`) | **~85.1K** (`junegunn/fzf`) | ~17.3K (`ast-grep/ast-grep`) |
| **Written In** | Rust | Rust | Go | Rust (tree-sitter grammars) |
| **Binary** | Single static binary | Single static binary | Single static binary | Single static binary (`sg`) |
| **Platforms** | macOS, Linux, Windows, BSD | macOS, Linux, Windows | macOS, Linux, Windows | macOS, Linux, Windows |
| **Respects .gitignore** | ✅ by default | ✅ by default | ⚠️ built-in walker, or pipe from `rg`/`fd` | ✅ default |
| **Interactive TUI** | ❌ (pipe into fzf) | ❌ | ⚡ core product | ❌ (LSP server for IDEs instead) |
| **Regex** | ✅ (Rust + PCRE2 engine) | ✅ (filename matching) | ❌ (fuzzy match only) | ⚠️ pattern syntax, not regex |
| **AST / Syntax-Aware** | ❌ | ❌ | ❌ | ⚡ core product (80+ languages) |
| **Auto-fix / Rewrite** | ❌ | ❌ | ❌ | ✅ code actions, YAML rules |
| **License** | Apache-2.0 / Unlicense | Apache-2.0 | MIT | MIT |
| **Price** | Free | Free | Free | Free |

## Detailed Analysis

### 1. ripgrep — The Content-Search Standard

ripgrep (`BurntSushi/ripgrep`, Rust, Apache-2.0/Unlicense) is the tool that replaced `grep -R` on most machines years ago, and **v16.0.0 (2026-11-22)** — the first major release since v14 in early 2024 — kept the promise: mostly bug fixes, minor performance improvements, and three genuinely useful new flags:

- **`--in` / `--in0`** — point ripgrep at a list of file paths (line- or NUL-delimited) instead of a directory. Ideal when you've already narrowed the blast radius (e.g. `rg --in filelist.txt 'TODO'`), and it's what makes rg the natural backend for fzf on huge repos.
- **`-G/--glob-not`** — the recommended way to negate a glob (`rg -G '*.toml' pattern` instead of `rg -g '!*.toml'`); cleaner and less error-prone than the `!` spelling.
- **`RIPGREP_THREADS`** — a new environment variable to set the default thread pool for parallel search (CLI `-j` still wins).

Also in 16.0.0: `riscv64` release binaries re-added, and the release pipeline now ships for ~30 targets. The v14 line (2023) had already brought PCRE2 support, hyperlink output, and the regex-engine rewrite that still underpins the tool's speed today.

#### Pros
- **Fastest full-repo regex content search in the free tier** — SIMD-accelerated Rust engine, parallel file walking, and smart defaults (skips `.gitignore`d, hidden, and binary files out of the box)
- **The new `--in` flag (16.0.0)** makes "search only these 500 files" a first-class workflow instead of a `find -exec` hack
- **Zero-config on day one** — install one static binary and it just works on any repo; PCRE2 is available for regex features the default engine can't express
- **Stable, conservative release cadence** — major versions roughly every 2 years (13 → 14 → 16), so scripts written against v14 still run on v16

#### Cons
- **Content-only** — it answers "where does X appear?", not "which file named X exists?" (that's fd's job)
- **No interactive mode** — pipe it into fzf and you lose nothing, but rg itself is list output only
- **Line-oriented by default** — multiline/AST work needs `-U` or a move to ast-grep
- **No rewrite capability** — read-only search; the moment you want to *fix* a pattern across a repo, reach for ast-grep or `sed`

### 2. fd — The Friendly, Fast `find`

fd (`sharkdp/fd`, Rust, Apache-2.0) is the default answer to "find a file by name" in 2026. **v10.5.2 (2026-11-07)** is a quiet bugfix line on the mature v10 series: invalid zsh completion syntax fixed, `--format` now writes raw bytes (not U+FFFD) when piping, so non-UTF-8 filenames survive into downstream tools, jemalloc restored as the default allocator on supported systems, and an integer-overflow guard when parsing size predicates. Release cutting has moved to the community (tmccombs cut 10.5.x), with the repo still pushed 2026-12-29.

The defaults are what people actually remember: **case-insensitive, whole-word, `.gitignore`-aware, colorized** — `fd 'README'` finds `README.md` without thinking, where `find . -name 'README.md'` requires the exact string.

#### Pros
- **Best defaults of the four** — case-insensitive + whole-word + gitignore-aware out of the box; the 2017 project benchmark measured fd roughly **2–3× faster than GNU find** on a 10-million-file tree, and v10.x keeps that lead with parallel walking
- **Scripting-friendly** — `-0` NUL output, `--exec`/`--exec-batch` run commands directly on results, `--format` templates for custom output
- **One small static binary** (Apache-2.0) with first-class macOS/Linux/Windows builds and official `.deb` packages
- **The `.fdignore` file** — per-project ignore rules on top of `.gitignore`, perfect for vendored dependencies

#### Cons
- **Filenames only** — the moment you need content, you're back to rg
- **Release cadence is slow on purpose** — the v10.5.x line is bugfix-only; feature work moves in quarterly bursts, not weekly
- **No interactive layer** — combine with fzf (`fd | fzf`) to get selection
- **Windows builds lag in polish** — path-verbatim quirks (UNC paths, `\\?\` prefixes) kept needing fixes through 10.5.1

### 3. fzf — The Interactive Layer Everything Plugs Into

fzf (`junegunn/fzf`, Go, MIT) is the most-starred tool in this comparison at **~85.1K stars**, and **v0.77.0 shipped 2026-12-26 — four days before this article was written.** The 0.76/0.77 window was the most feature-dense fzf has shipped in a year:

- **`--preview2` / `--preview2-window` (0.77.0)** — a second preview window next to the first. `git ls-files | fzf --preview 'git log --oneline {}' --preview2 'cat {}' --preview2-window 30%` gives you a file list, its commit history, and its content at once — a poor man's IDE.
- **`restore-excluded` (0.77.0)** — `CTRL-Z` un-does an exclusion in `CTRL-R` (Bash 4+) / `CTRL-_` in Fish; previously there was no undo in multi-select flows.
- **Highlight background colors** (`hl-bg`, `current-hl-bg`, `selected-hl-bg`) — highlight substrings now get their own background, layered over ANSI colors.
- **`toggle-zoom` (0.76.0)** — `alt-z` flips between the `--height` area and fullscreen without losing your place.
- **Security hardening** for `fzf-tmux` and `fzf-preview.sh`, plus wait groups so `reload`/`preview` updates stop racing.

fzf's core model hasn't changed since 2015: it's a fuzzy filter over stdin. What changed is how much of your workflow it can *display* — with two previews, a ghost-text placeholder (0.61), and the built-in file walker that respects `.gitignore` since the 0.5x line, fzf now sits comfortably between "fuzzy finder" and "terminal workbench."

#### Pros
- **The interactive layer for everything else** — `rg` / `fd` / `git branch` / `ps -ef` all become navigable menus; the de facto standard TUI selection UX on Unix in 2026
- **Millisecond filtering over millions of lines** — the project's hyperfine suite (shipped with releases) runs `--filter` on a ~5.5M-line / ~897MB input and returns the top 30 in milliseconds
- **Active on a rolling cadence** — v0.77.0 released 2026-12-26; the 0.7x line has shipped ~10 releases in the last 12 months
- **MIT-licensed, one Go binary, no dependencies** — install anywhere, including on machines that can't run Rust/Node toolchains

#### Cons
- **It doesn't search on its own** — fuzzy ranking a *list* you give it; the value comes from the pipeline (pair it with rg/fd or a built-in walker)
- **Fuzzy ≠ regex** — when you need exact pattern semantics, fzf's match model can misrank; use `--exact` or hand the pattern to rg
- **No Windows-native TUI culture** — it runs on Windows, but the community, integrations, and shell keybindings (Bash/Zsh/Fish/Nushell) are Unix-first
- **Preview commands are shell snippets** — `--preview`/`--preview2` run arbitrary commands; that's power and an injection surface if you run fzf against untrusted input lists

### 4. ast-grep — Search That Understands Your Code

ast-grep (`ast-grep/ast-grep`, binary `sg`, Rust + tree-sitter, MIT) is the tool for the moment regex breaks: "rename this *function*, but not the string literals or comments that mention it." At **~17.3K stars** it's the youngest ecosystem of the four, and the **0.51.x line (2026-10 → 2026-12)** has been steadily hardening it into a production lint/rewrite tool:

- **0.51.0 (2026-10-15)** — security policy revision, WASM linting fix, `--update-all` now preserves files when writes fail
- **0.51.1–0.51.2** — config now rejects unknown top-level keys (stricter schemas), LSP columns moved to UTF-16 code units, `sg test` fails when no tests run
- **0.51.3** — **built-in `sg outline` rules** loaded from project config (project-wide symbol outline, like LSP's "Go to Symbol" for the terminal), npm package now requires Node 20+
- **0.51.4 (2026-12-12)** — outline fixes for Go multi-name consts and Python plain imports, nested snapshot directories on `sg update`, raised rule-file node limits

Underneath: AST pattern matching via tree-sitter for **80+ languages** (the 0.39 line of 2025 added Nix and Solidity), YAML rule files with auto-fix, an LSP server for IDE integrations (VS Code, Neovim), and `sg scan` for repo-wide enforcement in CI.

#### Pros
- **The only syntax-aware tool in the comparison** — patterns are AST isomorphs; `sg r -p 'console.log($X)' -u` rewrites every `console.log` call without touching the word "console.log" in a comment or string
- **Repo-scale rewrites are safe and reviewable** — YAML rules + `sg scan --json` in CI, with snapshot tests (`sg test`) pinning expected output
- **LSP server + IDE integration** — the same rule engine powers editor code actions; rules written once work in terminal and IDE
- **Single static binary, MIT, zero config to start** — `sg p 'pattern'` works immediately; 0.51.4's stricter config validation catches typos early

#### Cons
- **Tree-sitter parse cost** — AST matching is per-file parsing; on a huge monorepo a full `sg scan` is slower than `rg` scanning the same tree (you're trading I/O-bound search for compute-bound parsing)
- **Pattern syntax has a learning curve** — metavariables (`$X`), strictness levels, and YAML rule structure all need a weekend of familiarity
- **Smallest community of the four** (~17K stars) — fewer example rules and third-party integrations than rg/fzf's ecosystems
- **Language coverage follows tree-sitter** — exotic or brand-new languages may lack a grammar until tree-sitter ships one

## Pricing Comparison

All four are free, single-binary, no-account open source — the pricing comparison is mostly about license posture and install channels.

| Cost Dimension | ripgrep | fd | fzf | ast-grep |
|----------------|---------|----|----|----------|
| **License** | Apache-2.0 / Unlicense | Apache-2.0 | MIT | MIT |
| **Free tier** | 100% of features | 100% of features | 100% of features | 100% of features |
| **Paid tiers** | None | None | None | None |
| **Install channels** | pkg, apt, brew, scoop, cargo | pkg, apt, brew, scoop, `.deb` | pkg, apt, brew, scoop, npm | npm, pip, cargo, brew, scoop |
| **Hidden costs** | None | None | None | None |
| **Account required** | ❌ | ❌ | ❌ | ❌ |
| **Commercial use** | Permitted (all licenses) | Permitted | Permitted | Permitted |

The only real cost is ops: four more binaries in your `$PATH`, four more tools to keep updated. All four ship signed static binaries, so one `brew update` (or distro package update) covers them.

## Performance Benchmarks

These are published numbers, not a single lab's head-to-head — each project has benchmarked itself, and the four tools don't really compete on the *same* workload:

| Workload | Published Number | Source |
|----------|------------------|--------|
| Full-repo regex content search | ripgrep ≈ **5× faster than `grep -R`**, **~1.5× faster than ag** | BurntSushi's ripgrep project blog (2016); v16.0.0 (2026-11) added further "minor performance improvements" |
| Filename search on a 10M-file tree | fd ≈ **2–3× faster than GNU `find`**, parallel walking | sharkdp/fd project benchmark (2017); v10.x keeps the lead |
| Fuzzy-filter 5.5M lines (~897MB stdin) | top-30 ranking returned in **milliseconds** | fzf `hyperfine` benchmark suite, run with each release |
| AST search + auto-fix, repo-wide | **no public head-to-head** — tree-sitter parse rate (millions of nodes/s, multi-core) is the practical ceiling; expect `sg scan` to be slower than `rg` on the same tree, faster in *precision* | ast-grep project docs (0.51.x) |

How to read this:

- **The numbers order the field within each workload, not across workloads.** rg beats fd on content; fd beats rg on filenames; fzf beats both on *interactive ranking*; ast-grep beats all three on *syntactic precision*. Nobody wins "all four questions."
- **The 2016–2017 benchmark numbers still hold directionally** — modern CPUs close the absolute gap, but relative rankings (SIMD parallel Rust > single-threaded C `grep`; parallel walker > `find`) haven't flipped.
- **ast-grep's "slower than rg" is the price of correctness** — you're running a parser, not a byte scanner. On a 10M-line monorepo that matters; on a normal repo it's sub-second either way.
- **fzf's latency is UI-bound, not CPU-bound** — the fuzzy pass over 5M lines is fast; what you actually feel is rendering, which is why 0.74+ ships synchronized-update rendering and 10–23% less terminal output.

## Verdict

- **You need to find text in your codebase** → **ripgrep 16.** The 71.4K-star default for a reason. New in 16.0.0: `--in` for "search only this file list" and `RIPGREP_THREADS` for pinning the pool.
- **You need to find a file by name** → **fd.** Best defaults in the class (case-insensitive, whole-word, gitignore-aware), 2–3× faster than `find` on big trees, and `-0 | rg` / `| fzf` makes it the head of every pipeline you'll build.
- **You want the interactive layer — picking anything from any list** → **fzf 0.77.** The new `--preview2` + `toggle-zoom` + `restore-excluded` make it a genuine mini-workbench: file list, commit history, and content, one keybinding away.
- **Regex stops working and syntax starts mattering** (renames, call-site migration, structural lint, CI-wide auto-fix) → **ast-grep 0.51.** The only AST-aware tool here; 0.51.x's `sg outline`, stricter config, and LSP make it production-grade for the first time.
- **Build the 2026 default stack** → `fd` (files) + `rg` (content) + `fzf` (selection, `CTRL-T` / `CTRL-R` bindings) + `sg` (structural rules in CI). All four are free, all four are one static binary, all four are still moving — fzf shipped four days before this article.

One-liner: **rg searches content, fd finds files, fzf makes them interactive, ast-grep understands syntax.** Install all four; use each at the layer it owns.

## Data Sources

- GitHub API star/release data, verified 2026-12-31: `BurntSushi/ripgrep` 71,405 stars · `sharkdp/fd` 45,689 · `junegunn/fzf` 85,135 · `ast-grep/ast-grep` 17,285 — https://api.github.com/repos/{owner}/{repo}
- ripgrep v16.0.0 release notes (`--in`/`--in0`, `-G/--glob-not`, `RIPGREP_THREADS`, riscv64 binaries, published 2026-11-22): https://github.com/BurntSushi/ripgrep/releases/tag/16.0.0 · full changelog: https://ripgrep.dev/changelog
- ripgrep speed benchmark (≈5× vs `grep -R`, ≈1.5× vs ag): https://blog.burntsushi.net/ripgrep/ (project blog, 2016)
- fd v10.5.2 release notes (raw-bytes `--format` pipe fix, zsh completion fix, jemalloc default, published 2026-11-07): https://github.com/sharkdp/fd/releases/tag/v10.5.2
- fd vs `find` benchmark (≈2–3× on 10M-file tree): https://github.com/sharkdp/fd (README)
- fzf v0.77.0 release notes (`--preview2`, `restore-excluded`, highlight background colors, published 2026-12-26; v0.76.0 `toggle-zoom`, 2026-12-14): https://github.com/junegunn/fzf/releases/tag/v0.77.0
- fzf benchmark suite (hyperfine over ~5.5M-line / ~897MB input): https://github.com/junegunn/fzf (benchmark docs)
- ast-grep 0.51.4 release notes (outline fixes, stricter config, published 2026-12-12; 0.51.x line 2026-10 → 2026-12; 0.39 line added Nix/Solidity): https://github.com/ast-grep/ast-grep/releases · https://ast-grep.github.io/
- Licenses: ripgrep Apache-2.0/Unlicense · fd Apache-2.0 · fzf MIT · ast-grep MIT (GitHub API license field, checked 2026-12-31)

---

*Last updated: December 31, 2026*
