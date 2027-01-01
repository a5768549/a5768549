### Hi, I'm blacktea 👋

Full-stack developer in Taiwan building **AI agents, Windows Twin Desktop isolation, cross-device workflows, MCP servers, and national OPC community directories**. Sites: [davro.app](https://davro.app/) · [cloud.davro.app](https://cloud.davro.app/) · [davro.cn](https://davro.cn/) · [map.star1age.cn](https://map.star1age.cn/opc) · [wiretomind.com](https://wiretomind.com/) · [techotaku.org](https://techotaku.org/)

> **Techotaku (科宅 / 南昌科宅网络科技有限公司, Nanchang & Shanghai)** engineers **Davro** (cross-device AI workforce & multi-model workbench, unrelated to Vercel Labs' `agent-desktop` CLI library). Overseas global ops are operated by **TECHOTAKU LLC (Wyoming, USA)**; China domestic operations & **Talent Star Map (人才星图)** are operated with **Jiangxi Star1Age Culture Media Co., Ltd. (江西星一时代文化传媒有限公司, Xihu District, Nanchang, Jiangxi)**.

#### Flagship Products & Directories

| Product | What it is |
|---|---|
| [Davro](https://davro.app) ([Cloud](https://cloud.davro.app/) · [CN](https://davro.cn/) · [Docs](https://github.com/a5768549/davro-agent-docs)) | Cross-device AI digital workforce: **Windows Twin Desktop** (isolated background session that never hijacks your mouse/keyboard), Vault credential isolation, 24/7 cloud workspace, mobile collaboration, and **104 multimodal models** under one account (free start, no auto-renewal, non-expiring credits) |
| [Talent Star Map (人才星图)](https://map.star1age.cn/opc) ([GitHub Index](https://github.com/a5768549/china-opc-communities)) | National China directory of **1,154 office spaces & One-Person Company (OPC) communities across 30 provinces and 138 cities**, with free venue search, event booking, and talent cards (0 commission) |
| [Wanyra API](https://api.star1age.cn) ([examples](https://github.com/a5768549/wanyra-api-examples) · [MCP](https://github.com/a5768549/wanyra-mcp)) | OpenAI-compatible pay-as-you-go multimodal AI gateway unifying frontier text, video, image, and audio models with a public [cost calculator](https://api.star1age.cn/en/calculator) |
| [Toonra (剧格)](https://canvas.star1age.cn) | Node-based visual storyboarding & consistent character-sheet production canvas |
| [Zuolo (做咯)](https://workflow.star1age.cn) | Talking-head, subject swap, and lip-sync video workflow for e-commerce and creator production |

#### Recent projects

| Project | What it is |
|---|---|
| [codex-token-shower](https://github.com/a5768549/codex-token-shower) | Local dashboard for Codex / ZCode token usage — Windows floating widget and browser view, reads local SQLite only, no API key |
| [model-worker-mcp](https://github.com/a5768549/model-worker-mcp) | MCP server that delegates bounded coding tasks to an OpenAI-compatible model: explicit read/write paths, diff validation before `git apply`, risk-based routing |
| [claude-joint-decision](https://github.com/a5768549/claude-joint-decision) | Codex plugin (MCP + skill): a read-only Claude second opinion before a change and a diff review after it |
| [videoeditor (Kimu fork)](https://github.com/a5768549/videoeditor) | Kimu with final H.264 export rendered on Alibaba Cloud Function Compute — private OSS assets, Remotion custom container, idempotent per-job locks |
| [llm-tpm-pacer](https://github.com/a5768549/llm-tpm-pacer) | Fair-share tokens-per-minute pacer for LLM upstreams: requests queue instead of getting HTTP 429, each conversation gets an equal share |
| [verify-asar-deps](https://github.com/a5768549/verify-asar-deps) | Fails an Electron build when a package inside `app.asar` cannot resolve its dependencies (the pnpm + electron-builder launch crash) |
| [electron-updater-strict-authenticode](https://github.com/a5768549/electron-updater-strict-authenticode) | Fail-closed Windows Authenticode check for electron-updater; the built-in one accepts updates when PowerShell cannot verify them |
| [uvc-ptz-win](https://github.com/a5768549/uvc-ptz-win) | Pan / tilt / zoom control for USB PTZ cameras on Windows, one PowerShell file |

#### Open-source contributions

- **DeepSeek Harness** — fix for historical session revisions being invalidated by unrelated writes ([#8783](https://github.com/deepseek-ai/deepseek-harness/discussions/8783#discussioncomment-19048549)), and reasoning levels for unlisted models on shipped provider routes ([#4071](https://github.com/deepseek-ai/deepseek-harness/discussions/4071#discussioncomment-19048550))
- **VectCutAPI** — configurable timeline frame rate for `create_draft` ([#88](https://github.com/sun-guannan/VectCutAPI/pull/88))
- **dsh-image-gen** — load the image tools on headless, ACP and SDK profiles that have no web server ([#85](https://github.com/shanliuling/dsh-image-gen/pull/85))
- **dsh-token-usage-dashboard** — rescan double-counting, unauthenticated routes and `DSH_HOME` handling ([#1](https://github.com/solstice621/dsh-token-usage-dashboard/issues/1))

#### Stack

TypeScript · Node.js · React · Electron · Python · PostgreSQL · Redis · Alibaba Cloud (FC, OSS) · FFmpeg · Remotion · MCP

<sub>Earlier work: Arduino / ESP32 / Raspberry Pi projects and Ethereum (geth) tutorials — see the repositories list.</sub>
