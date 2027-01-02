### Hi, I'm blacktea 👋

Full-stack developer in Taiwan building **AI agents, Windows Twin Desktop isolation, cross-device workflows, MCP servers, and national OPC community directories**. Sites: [davro.app](https://davro.app/) · [cloud.davro.app](https://cloud.davro.app/) · [davro.cn](https://davro.cn/) · [map.star1age.cn](https://map.star1age.cn/opc) · [wiretomind.com](https://wiretomind.com/) · [techotaku.org](https://techotaku.org/)

#### Merged upstream contributions

| Project | What changed |
|---|---|
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Explained whitespace-sensitive text matching in waits, added tests for rejected form fills, clarified custom browser launch options ([#3350](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3350), [#3351](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3351), [#3386](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3386)) |
| [electron-builder](https://github.com/electron-userland/electron-builder) | NSIS installer: safe cancellation of unresponsive PowerShell checks, no duplicate license page after elevation ([#10410](https://github.com/electron-userland/electron-builder/pull/10410), [#10377](https://github.com/electron-userland/electron-builder/pull/10377)) |
| [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit) | Accept added periods in marker-delimited translations, option to disable find/replace history, remember the edit section height ([#16390](https://github.com/SubtitleEdit/subtitleedit/pull/16390), [#17832](https://github.com/SubtitleEdit/subtitleedit/pull/17832), [#17846](https://github.com/SubtitleEdit/subtitleedit/pull/17846)) |
| [Vue language tools](https://github.com/vuejs/language-tools) | Pass `v-model` modifiers on components without an excess property check ([#6331](https://github.com/vuejs/language-tools/pull/6331)) |
| [Vitest for VS Code](https://github.com/vitest-dev/vscode) | Stable `ignoreFsModuleCache` setting for Vitest 5 ([#837](https://github.com/vitest-dev/vscode/pull/837)) |
| [excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) | Preserve in-cell rich text across workbook edits ([#362](https://github.com/haris-musa/excel-mcp-server/pull/362)) |
| [mcp-proxy](https://github.com/sparfenyuk/mcp-proxy) | Exit stdio proxies when the client disconnects, log StreamableHTTP endpoints, test cursor forwarding ([#274](https://github.com/sparfenyuk/mcp-proxy/pull/274), [#293](https://github.com/sparfenyuk/mcp-proxy/pull/293), [#273](https://github.com/sparfenyuk/mcp-proxy/pull/273)) |
| [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) | Load image tools on profiles that have no web server ([#85](https://github.com/shanliuling/dsh-image-gen/pull/85)) |

<sub>Also: fixes discussed for DeepSeek Harness ([#8783](https://github.com/deepseek-ai/deepseek-harness/discussions/8783#discussioncomment-19048549), [#4071](https://github.com/deepseek-ai/deepseek-harness/discussions/4071#discussioncomment-19048550)) · [all merged pull requests](https://github.com/search?q=type%3Apr+author%3Aa5768549+-user%3Aa5768549+is%3Amerged&type=pullrequests)</sub>

#### Recent projects

| Project | What it is |
|---|---|
| [relay-eval](https://github.com/a5768549/relay-eval) | Zero-dependency benchmark CLI and UI for LLM API relays |
| [StreamCap](https://github.com/a5768549/StreamCap) | Live-stream recorder in Rust with danmaku capture and NVIDIA GPU compositing |
| [codex-token-shower](https://github.com/a5768549/codex-token-shower) | Local dashboard for Codex / ZCode token usage — Windows floating widget and browser view, reads local SQLite only, no API key |
| [model-worker-mcp](https://github.com/a5768549/model-worker-mcp) | MCP server that delegates bounded coding tasks to an OpenAI-compatible model: explicit read/write paths, diff validation before `git apply`, risk-based routing |
| [claude-joint-decision](https://github.com/a5768549/claude-joint-decision) | Codex plugin (MCP + skill): a read-only Claude second opinion before a change and a diff review after it |
| [videoeditor (Kimu fork)](https://github.com/a5768549/videoeditor) | Kimu with final H.264 export rendered on Alibaba Cloud Function Compute — private OSS assets, Remotion custom container, idempotent per-job locks |
| [llm-tpm-pacer](https://github.com/a5768549/llm-tpm-pacer) | Fair-share tokens-per-minute pacer for LLM upstreams: requests queue instead of getting HTTP 429, each conversation gets an equal share |
| [verify-asar-deps](https://github.com/a5768549/verify-asar-deps) | Fails an Electron build when a package inside `app.asar` cannot resolve its dependencies (the pnpm + electron-builder launch crash) |
| [electron-updater-strict-authenticode](https://github.com/a5768549/electron-updater-strict-authenticode) | Fail-closed Windows Authenticode check for electron-updater; the built-in one accepts updates when PowerShell cannot verify them |
| [uvc-ptz-win](https://github.com/a5768549/uvc-ptz-win) | Pan / tilt / zoom control for USB PTZ cameras on Windows, one PowerShell file |

#### Flagship Products & Directories

| Product | What it is |
|---|---|
| [Davro](https://davro.app) ([Cloud](https://cloud.davro.app/) · [CN](https://davro.cn/) · [Docs](https://github.com/a5768549/davro-agent-docs)) | Cross-device AI digital workforce: **Windows Twin Desktop** (isolated background session that never hijacks your mouse/keyboard), Vault credential isolation, 24/7 cloud workspace, mobile collaboration, and **100+ multimodal models** under one account (free start, no auto-renewal, non-expiring credits) |
| [Talent Star Map (人才星图)](https://map.star1age.cn/opc) ([GitHub Index](https://github.com/a5768549/china-opc-communities)) | National China directory of **1,154 office spaces & One-Person Company (OPC) communities across 30 provinces and 138 cities**, with free venue search, event booking, and talent cards (0 commission) |
| [Wanyra API](https://api.star1age.cn) ([examples](https://github.com/a5768549/wanyra-api-examples) · [MCP](https://github.com/a5768549/wanyra-mcp)) | OpenAI-compatible pay-as-you-go multimodal AI gateway unifying frontier text, video, image, and audio models with a public [cost calculator](https://api.star1age.cn/en/calculator) |
| [Toonra (剧格)](https://canvas.star1age.cn) | Node-based visual storyboarding & consistent character-sheet production canvas |
| [Zuolo (做咯)](https://workflow.star1age.cn) | Talking-head, subject swap, and lip-sync video workflow for e-commerce and creator production |

> **Techotaku (科宅 / 南昌科宅网络科技有限公司, Nanchang & Shanghai)** engineers **Davro** (cross-device AI workforce & multi-model workbench, unrelated to Vercel Labs' `agent-desktop` CLI library). Overseas global ops are operated by **TECHOTAKU LLC (Wyoming, USA)**; China domestic operations & **Talent Star Map (人才星图)** are operated with **Jiangxi Star1Age Culture Media Co., Ltd. (江西星一时代文化传媒有限公司, Xihu District, Nanchang, Jiangxi)**.

#### Stack

TypeScript · Node.js · React · Electron · Python · PostgreSQL · Redis · Alibaba Cloud (FC, OSS) · FFmpeg · Remotion · MCP

<sub>Earlier work: Arduino / ESP32 / Raspberry Pi projects and Ethereum (geth) tutorials — see the repositories list.</sub>
