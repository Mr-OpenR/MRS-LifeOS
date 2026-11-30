# MRS LifeOS

**Personal intelligence & management — local-first, portable, private.**

Version 1.0.0 | MIT | Prepared for Muhammad Rehan Saghir

MRS LifeOS unifies a personal assistant, structured memories, reusable skills, knowledge, mind maps, finances, health, habits, family, tasks, career, projects, documents, goals and reporting. It is an initial working release, not a certified accounting, clinical or security product. No npm packages, external CDN, cloud account, analytics or paid AI subscription is required for the core application.

## Quick start (Windows / macOS / Linux)

1. Extract this ZIP to a writable directory. Install Node.js 22 or newer from https://nodejs.org/ if not already installed. The runtime is not bundled; no npm install is necessary.
2. Windows: double-click `START-WINDOWS.bat`. macOS: open Terminal, `cd` to this folder and run `sh START-MAC.command`. Linux: `sh START-LINUX.sh`. All platforms can instead run `node server.mjs`.
3. Open **http://127.0.0.1:8787/** in a recent browser. Keep the server terminal open. Copy the random server token shown in that terminal if using AI or sync; do not publish it.
4. Create a master password of at least 12 characters (prefer a unique long passphrase). Save it in a secure password manager. There is no password reset service.
5. Use Settings > Encrypted backup regularly. The vault lives in browser IndexedDB, not the ZIP; moving the directory alone does not migrate data. Restore your encrypted `.mrs-vault` on another device to move your records.
6. Optional: install local AI below. Core functions work without AI and without internet after initial app caching.

## Android, iOS and other computers

A browser/PWA uses the same interface. Install it from your browser's install or Add to Home Screen menu when available. Mobile operating systems cannot execute the desktop Node ZIP directly. To access from another device, host the server on a trusted computer behind HTTPS. Plain LAN HTTP at a non-localhost IP does not provide the secure context required for encryption and offline caching. Do not forward the raw HTTP port to the internet. See [Deployment](docs/DEPLOYMENT.md). Each browser has a separate vault; use manual encrypted sync or encrypted backups. Mobile OS restrictions may remove local data. Keep backups.

## AI and OCR (optional)

Install the external MIT-licensed Ollama project (https://ollama.com/download). Use a build that supports GLM-OCR. Run:

```sh
ollama pull phi4-mini:3.8b
ollama pull glm-ocr:q8_0
ollama list
```

Keep Ollama running locally on port 11434. In LifeOS Settings enter the server token; set engine `ollama` and model `phi4-mini:3.8b`. Ask a question in AI assistant. For OCR, open Document OCR, choose a PNG/JPEG/WebP (max 8 MB), select recognition mode, and review output before saving to Knowledge. PDF input is not parsed directly: render scanned pages to image using your device's tools, then upload each page. OCR results are never automatically posted as bank transactions. The model downloads total about 4.3 GB, not counting runtime or other files. Models are downloaded separately and not included in this repository. Actual speed and RAM use depend on hardware and context. See [AI guide](docs/AI.md) for llama.cpp alternative and troubleshooting.

## Core workflows

| Area | Workflow |
|---|---|
| Finance | Create Accounts first, then Transactions. Income, Expense, Transfer, Refund, Interest and Debt principal are separate. Amounts are positive, two decimals. Same-currency transfers are excluded from income and spending. |
| Reports | Select a reporting month and module; choose Print / Save as PDF in the system print dialog. CSV export and import use each module's exact template. |
| Memory | Add confirmed or unverified facts, preferences and procedures with source and notes. Choose to include relevant confirmed memories when chatting. |
| Skills | Add title, instructions, scope and notes; select a skill explicitly when sending a prompt. Skills guide responses, not executable permissions. |
| Mind maps | Create a node with unique title, optionally select a parent; tree diagram generated automatically. Edit parent to rearrange. Export SVG or print. |
| Health / habits | Enter dated measurements with units and habit completion status. Review records and print reports. Not a medical diagnosis tool. |
| Family / documents | Track family profiles, events, references, and expiry dates. Document module is an index, not binary attachment storage. |
| Tasks / calendar / projects / goals | Record dates, statuses, priorities and progress. Dashboard shows overdue tasks and habit completion. |
| Assistant / OCR | Authorize context explicitly, send to local server, review, save conversation or OCR text if wanted. |
| Sync | Settings > set server token > push encrypted vault. On another device unlock/create a vault, set same token and pull snapshot with source vault password. Export both first. Conflicts are rejected; no auto-merge. |

Detailed instructions: [User guide](docs/USER-GUIDE.md), [Architecture](docs/ARCHITECTURE.md), [Deployment](docs/DEPLOYMENT.md), [AI](docs/AI.md), [Testing](docs/TESTING.md), [Roadmap](docs/ROADMAP.md), [Security](SECURITY.md), [Credits](CREDITS.md), [Support](SUPPORT.md).

## GitHub publishing

Create an empty repository `mrs-lifeos` on GitHub. Review files and ensure there are no personal records or model weights. From this directory:

```sh
git init
git add .
git commit -m "Initial MRS LifeOS release"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/mrs-lifeos.git
git push -u origin main
```

Suggested description: `Private local-first personal AI assistant, finance, health, family, memory and knowledge management PWA with local OCR and PDF reporting.` Suggested topics: `local-first`, `pwa`, `personal-assistant`, `privacy`, `ollama`, `ocr`, `finance`, `mit-license`. GitHub Actions test workflow included. GitHub Pages is not sufficient for server-side AI or sync; the core interface can be hosted at a dedicated HTTPS origin (root path required). No repository is created or pushed by this archive.

## License and thanks

Application source is MIT. We gratefully acknowledge Node.js, Ollama, llama.cpp, Microsoft Phi, Z.ai GLM-OCR and the web standards community. Native browser features replace React, Vite, Chart.js and PDF libraries in this build to eliminate dependencies. Optional external runtimes may contain separately licensed components. No claim of strict MIT-only licensing for the whole operating environment is made. See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) and [CREDITS.md](CREDITS.md).
