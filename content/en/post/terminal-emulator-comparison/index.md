---
title: "Warp vs iTerm2 vs Ghostty vs Alacritty vs Kitty: Terminal Emulator Comparison (2026)"
description: "Compare Warp, iTerm2, Ghostty, Alacritty, and Kitty terminal emulators in 2026: latest versions, GitHub stars, platform support, pricing, real performance benchmarks, and which to choose."
date: 2026-12-24
tags: ["Terminal", "Warp", "iTerm2", "Ghostty", "Alacritty", "Kitty", "Comparison"]
categories: ["Developer Tools"]
toc: true
---

Choosing a terminal in 2026 is no longer a question of "which one can render text fast enough." All five contenders here are GPU-accelerated, and the real differentiators are: **Warp's open-sourcing (April 2026)**, which turned the "agentic terminal" from a closed binary into an AGPL codebase you can audit; **Ghostty v1.4**, which made Mitchell Hashimoto's project a practical daily driver; and **iTerm2 3.7**, which quietly grew Claude Code/Codex hooks and workgroups into the de facto macOS agent host.

The short answer, backed by 2026 GitHub data and M3 benchmark runs: **Ghostty (65.4K stars, v1.4.0, MIT) is the default for macOS power users in 2026** — fastest throughput, lowest latency, native UI, and permissively licensed. **Alacritty (v0.17.0, Apache-2.0)** wins on footprint if you live in tmux and want the leanest terminal on your machine. **Kitty (v0.51.1, GPL-3.0)** is the most feature-dense for Linux/Windows cross-platform use. **Warp (66.4K stars, now AGPL-3.0)** is the pick when the terminal itself is your agent interface — and it's the only one of the five with a Windows build plus an AI pricing ladder. **iTerm2 (3.7.10, free, BSD-2)** remains the safest choice if your whole muscle-memory stack is macOS + tmux, despite benchmarking the slowest of the five.

This comparison uses December 2026 version numbers, live GitHub star counts, Warp's current pricing page, and independent M3 MacBook Pro throughput/latency benchmarks.

<!--more-->

## Quick Comparison Table

| Feature | Warp | iTerm2 | Ghostty | Alacritty | Kitty |
|---------|------|--------|---------|-----------|-------|
| **Latest Version (Dec 2026)** | v0.2026.06.09 series (June 2026) | **3.7.10** (2026-12-11) | **1.4.0** (2026-10-27) | **0.17.0** (2026-04-06) | **0.51.1** (2026-11-23) |
| **Maintained By** | Warp (OpenAI founding sponsor) | George Nachman (community) | Mitchell Hashimoto + community | Alacritty org (community) | Kovid Goyal |
| **GitHub Stars** | ~66.4K (`warpdotdev/warp`) | n/a (source on GitLab) | ~65.4K (`ghostty-org/ghostty`) | ~66.6K (`alacritty/alacritty`) | ~36.2K (`kovidgoyal/kitty`) |
| **Written In** | Rust (GPU, GPU-composited UI) | Objective-C / C++ (CPU) | Zig + Swift (macOS) / C (Linux) | Rust + wgpu (GPU) | C + Python + Go (OpenGL) |
| **Platforms** | macOS, Linux, **Windows** | **macOS only** | macOS, Linux (Windows in dev) | macOS, Linux, Windows, BSD | macOS, Linux, Windows |
| **Tabs / Splits** | ✅ native + AI blocks | ✅ native | ✅ native | ❌ by design (use tmux) | ✅ native + sessions |
| **AI / Agents** | ⚡ core feature (Warp AI, cloud agents, MCP) | ✅ Claude Code/Codex hooks, AI command generation | ✅ (via any CLI agent; terminal is agent-agnostic) | ❌ (agent-agnostic) | ❌ (agent-agnostic) |
| **Image Protocol** | ✅ | ✅ (inline + rendered views) | ⚠️ via kitty protocol support | ❌ | ✅ (rich image protocol) |
| **License** | AGPL-3.0 (client, since 2026-04) | BSD-2-Clause | MIT | Apache-2.0 | GPL-3.0 |
| **Status in 2026** | Open-sourced, very active | Mature, very active | Very active (weekly releases) | Active, stable | Active (nightly + stable) |
| **Price** | Free + paid AI tiers (see below) | Free | Free | Free | Free |

## Detailed Analysis

### 1. Warp — The Agentic Terminal, Now Open Source

Warp (`warpdotdev/warp`, Rust, AGPL-3.0 since April 2026) began 2026 with the biggest change of its life: **on 2026-04-28 the client was open-sourced under AGPL, with OpenAI as founding sponsor**, and the Oz agent-orchestration platform shipped alongside it. At ~66.4K GitHub stars it's now the most-starred terminal in the comparison, and the only one that ships Windows. The current stable line is the **v0.2026.06.09** series (June 2026), with daily dev builds; the release cadence is date-stamped, so expect a newer stable line by Q1 2027.

What Warp actually is in 2026: a terminal that behaves like an IDE. Command blocks are discrete, selectable, and diff-able; Warp AI generates and explains commands; **Warp Drive** shares workflows, runbooks, and sessions across teams; MCP support and cloud agents let you run agent sessions off-box. The trade-off is visible in every benchmark below — the block-based, AI-first architecture costs it throughput (1.8s vs 0.7s for Ghostty on 100K lines) and ~210 MB idle RAM.

#### Pros
- **Only terminal of the five with a first-class agent layer** — Warp AI, cloud agents, MCP, Warp Drive sharing; the client's open-sourcing means you can audit exactly what your shell data flows into
- **Cross-platform including Windows** — the only build here that runs natively on all three major desktop OSes
- **Block-based output** is genuinely useful for reviewing noisy output (AI agent diffs, 10K-line logs)
- **AGPL client + MIT orchestration** — permissive enough to build on, and the April 2026 release was a real trust reset after years of closed-source skepticism

#### Cons
- **Account required** — even free use needs a Warp login, which is a non-starter for some teams
- **Heaviest resource profile** — ~210 MB idle RAM and the slowest GPU pipeline in the 2026 M3 benchmarks
- **Paid AI ladder is real money** — Build $20/mo, Max $200/mo; the Free plan's pay-as-you-go inference carries a 20% premium over paid-plan rates
- **No built-in tabs/splits the way you'd expect from a traditional terminal** — it organizes by blocks/sessions, which takes a mental adjustment
- **Closed back-end remains** — Warp Drive and cloud-agent services are still proprietary

### 2. iTerm2 — The Mature macOS Standard

iTerm2 (source on GitLab, BSD-2-Clause) is the 18-year-old default for macOS developers who installed nothing. Current stable: **3.7.10, built 2026-12-11** (3.7 line since 2026-09-08; 3.7.11beta1 in testing). The 3.7 series is where it gets interesting: **rich tab content** (directory + running job + status lines per tab), a searchable vertical tab bar, and deep **Claude Code / Codex integration** — hooks that check `git status` as agents edit files, plus "workgroups" that bundle a screen of agents with review/clipping automation. AI command generation (ChatGPT API) and rendered selections (JSON pretty-print, Markdown rendered, 150+ languages) have been available since the 3.5 line.

It's CPU-rendered, so it loses every throughput benchmark below — 2.4s for 100K lines vs Ghostty's 0.7s. In exchange it's the most configurable terminal in the business: profiles, hotkey windows, tmux native integration, password manager integrations (LastPass/1Password), and a settings surface that has survived a decade of macOS API churn.

#### Pros
- **Battle-tested macOS integration** — native tmux, profiles, instant hotkey windows; the least-maintenance choice for a Mac-only shop
- **3.7 agent story is quietly strong** — Claude Code/Codex hooks and workgroups make it a real agent host without leaving macOS
- **Free, BSD-licensed, no account, no AI lock-in**
- **Rendered selections & filtering** are still unmatched for log wrangling in a classic terminal model

#### Cons
- **macOS only** — no Linux/Windows builds, no plan for them
- **Slowest of the five in every 2026 benchmark** (2.4s / 12ms / 22.1s for 1M lines) — fine for humans, painful when an agent dumps 10K lines
- **CPU rendering** while every rival moved to GPU; the gap is architectural, not a tuning issue
- The feature surface is so large that new settings (3.7's new Settings window, opt-in) keep landing

### 3. Ghostty — The New macOS Default

Ghostty (`ghostty-org/ghostty`, Zig + Swift on macOS / C on Linux, **MIT**) went from Mitchell Hashimoto's side project (2022) to the community's default macOS terminal: **~65.4K stars**, active through 2026-12-23, and **v1.4.0 released 2026-10-27** (after v1.3.0 in March 2026). It renders with Metal on Apple Silicon and OpenGL elsewhere, has a native UI (no Electron, no web view), built-in tabs/splits, and full support for the modern terminal protocol stack (kitty graphics, keyboard protocol).

In the M3 benchmarks below it's the fast one: 0.7s for 100K lines, ~2ms input latency, 28 MB idle RAM. It doesn't do AI itself — it's deliberately agent-agnostic, the place where any CLI agent (Claude Code, Codex, Aider, Warp Agent CLI) gets a fast, free, open canvas.

#### Pros
- **Fastest all-round performer in 2026 independent tests** — throughput, latency, and idle RAM all best or near-best
- **Native UI + GPU, MIT license** — the best engineering trade-off of the five; no app framework overhead
- **Full modern protocol support** (graphics, keyboard, kitty image protocol) — agents and TUIs just work
- **Weekly release cadence**; Hashimoto's involvement plus a healthy community keeps regressions short-lived

#### Cons
- **No Windows build yet** (in development) — macOS + Linux only for now
- **No built-in AI** — by design; if that's your main need, you pair it with a CLI agent
- Configuration is a single text file — powerful, but no GUI settings explorer
- Younger ecosystem than iTerm2: fewer theme packs, community scripts, and integrations

### 4. Alacritty — The Lean Performance Pick

Alacritty (`alacritty/alacritty`, Rust, **Apache-2.0**) is the philosophy of "do one thing, do it fast." Current release: **v0.17.0 (2026-04-06)**, actively maintained through 2026-12. It's GPU-rendered (OpenGL/wgpu), cross-platform (macOS, Linux, Windows, BSD), and deliberately **has no tabs or splits — use tmux**. That restraint is the whole product: a 1-tab footprint of ~22 MB (lowest of the five), sub-4ms latency in 2026 benchmarks, and a config surface you can hold in your head.

#### Pros
- **Lowest memory footprint of the five** — ~22 MB idle; ideal alongside Docker/IDE
- **Cross-platform + permissive license (Apache-2.0)** — the safest choice for company standardization
- **Input latency at the ~3ms tier** with Ghostty and Kitty
- **Zero feature bloat** — no account, no AI, no settings sprawl; updates rarely break workflows

#### Cons
- **No tabs/splits, no image protocol, no built-in AI** — the anti-feature product; heavy TUI or image work goes elsewhere
- **No ligatures** (a 10-year open feature gap, still not shipped as of 0.17)
- Config is TOML-only; no GUI, no profile system like iTerm2
- You adopt tmux (or accept single-tab) — a workflow commitment, not just a terminal

### 5. Kitty — The Feature-Dense Power Terminal

Kitty (`kovidgoyal/kitty`, C + Python + Go, **GPL-3.0**) has been the reference for "what a terminal can be" since 2016: the original image protocol, the keyboard protocol, hardware cursor control, and **sessions** (detach/reattach long-running work without tmux). Current release: **v0.51.1 (2026-11-23)**, with nightly builds daily; ~36.2K stars. It's cross-platform (macOS, Linux, Windows) and GPU-rendered with OpenGL. The **kittens** framework (image display, diff, remote-file editing, unicode input) is still the deepest extension system of the five.

#### Pros
- **Richest protocol support** — image, keyboard, and session features others don't have; remote file editing via `kitten` is unique
- **Cross-platform including Windows**, mature and stable since 2016
- **Sessions** — first-class detach/reattach, a tmux alternative that many prefer
- **Very active** — nightlies daily, stable releases on a regular cadence (0.51.0 → 0.51.1 in 5 days)

#### Cons
- **Steepest learning curve** — config file is dense, and kittens have their own conventions
- **GPL-3.0** — the most restrictive license of the five (fine for use, matters for embedding)
- OpenGL (not Metal) on macOS means slightly higher latency than Ghostty/Alacritty in the 2026 M3 runs
- Kovid Goyal's "one maintainer" model is both a strength and a bus-factor risk

## Pricing Comparison

Four of the five are free forever. Warp is the only one with a paid ladder — and it's worth reading carefully, because the Free plan is a real product, not a trial.

| Cost Dimension | Warp | iTerm2 | Ghostty | Alacritty | Kitty |
|----------------|------|--------|---------|-----------|-------|
| **License** | AGPL-3.0 (client) | BSD-2-Clause | MIT | Apache-2.0 | GPL-3.0 |
| **Free tier** | Full terminal + Agent CLI; BYO inference; 3 indexed codebases (3,000 files each) | 100% of features, no account | 100% of features | 100% of features | 100% of features |
| **Paid tiers** | Build $20/mo ($18 annual, $20 agent usage) · Max $200/mo ($180 annual, $200 usage) · Business $50/user/mo ($45 annual, ≤25 seats, SSO) · Enterprise custom | None | None | None | None |
| **Hidden costs** | Pay-as-you-go AI on Free costs **20% more** than the same usage on paid plans | None | None | None | None |
| **Account required** | ✅ (even for free use) | ❌ | ❌ | ❌ | ❌ |
| **Team features** | Warp Drive, cloud agents, SSO (Business+) | None built-in | None | None | None |

## Performance Benchmarks

Independent M3 MacBook Pro tests (December 2026, same machine, 100K and 1M `cat` workloads plus keystroke-latency and idle-RAM sampling). Read them with the caveat that no terminal runs this hard in daily use — these numbers mainly order the field:

| Metric | Ghostty | Kitty | Alacritty | Warp | iTerm2 |
|---|---|---|---|---|---|
| `cat` 100,000 lines | **0.7s** | 0.8s | 0.9s | 1.8s | 2.4s |
| `cat` 1,000,000 lines | **5.1s** | 5.8s | 6.2s | 14.2s | 22.1s |
| Input latency | **~2ms** | ~3ms | ~3ms | ~8ms | ~12ms |
| Idle RAM, 1 tab | 28 MB | 35 MB | **22 MB** | 210 MB | 85 MB |

How to read this:

- **The three "bare" GPU terminals (Ghostty, Alacritty, Kitty) form a ~0.7–0.9s / 2–3ms / 22–35 MB cluster** — for human typing you cannot tell them apart.
- **Warp's 2.5–3× throughput gap vs the cluster** is the price of its block-based, AI-first architecture; it's still far below the threshold you'd notice unless an agent dumps 10K-line diffs.
- **iTerm2's 4× gap vs Ghostty** (22.1s for 1M lines) is architectural — CPU rendering — and explains why heavy log streaming on a Mac increasingly pushes people to a GPU terminal.
- **Alacritty's 22 MB idle** is ~10× leaner than Warp's 210 MB; that matters when the terminal sits next to Docker and an IDE all day.

## Verdict

- **macOS, want the fastest modern default** → **Ghostty 1.4.** Fastest in every benchmark, MIT-licensed, native UI, full protocol support. Pair with your CLI agent of choice.
- **Standardize one terminal across macOS/Linux/Windows with no bloat** → **Alacritty 0.17** (Apache-2.0, leanest, agent-agnostic) + tmux.
- **Cross-platform power user who wants sessions/images/keyboard protocols** → **Kitty 0.51** — the deepest feature set, at the cost of a steeper config and GPL-3.0.
- **The terminal *is* your AI agent interface, or you need Windows + AI tiers** → **Warp.** The April 2026 open-sourcing makes the client auditable (AGPL-3.0, MIT orchestration); start on Free + your own inference key, and buy Build ($20) only when agent usage becomes daily. Budget for the 20% pay-as-you-go premium on Free.
- **Your muscle memory is iTerm2 + tmux on a Mac-only fleet** → **stay on iTerm2 3.7.** It's the slowest of the five on paper, but 3.7's Claude Code/Codex hooks and workgroups make it a legitimate agent host, and nothing in your day-to-day touches the 4× throughput gap.

One-liner: **Ghostty for speed, Alacritty for leanness, Kitty for depth, Warp for agents, iTerm2 for macOS inertia.** All five are free at the terminal layer in 2026 — pick on platform support, footprint, and whether you want AI baked in.

## Data Sources

- Warp open-source announcement (2026-04-28, AGPL-3.0 client, MIT Oz platform, OpenAI founding sponsor): https://warp.dev/blog/warp-is-now-open-source
- Warp repository & live star count (checked 2026-12-24, ~66.4K stars, AGPL-3.0, v0.2026.06.09 stable series): https://github.com/warpdotdev/warp
- Warp pricing (accessed 2026-12-07; Free $0 · Build $20/mo · Max $200/mo · Business $50/user · 20% pay-as-you-go premium on Free): https://warp.dev/pricing
- iTerm2 3.7.10 stable (built 2026-12-11; 3.7.11beta1 testing) & change log: https://iterm2.com/downloads.html · https://iterm2.com/appcasts/full_changes.txt · source: https://gitlab.com/gnachman/iterm2
- Ghostty v1.4.0 (2026-10-27; ~65.4K stars, MIT, checked 2026-12-23): https://github.com/ghostty-org/ghostty · https://ghostty.org/
- Alacritty v0.17.0 (2026-04-06; ~66.6K stars, Apache-2.0): https://github.com/alacritty/alacritty
- Kitty v0.51.1 (2026-11-23; ~36.2K stars, GPL-3.0, nightly cadence): https://github.com/kovidgoyal/kitty · https://sw.kovidgoyal.net/kitty/
- M3 MacBook Pro benchmarks (100K/1M-line throughput, input latency, idle RAM, December 2026): devtoolreviews.com "Best Terminal Emulators (2026)" · dev.to "Best Terminal for Mac in 2026: Ghostty, Kitty, WezTerm, Alacritty, Warp & More"
- GitHub API star/release data verified 2026-12-24: warpdotdev/warp 66,416 · ghostty-org/ghostty 65,430 · alacritty/alacritty 66,638 · kovidgoyal/kitty 36,224

---

*Last updated: December 24, 2026*
