# Credits & acknowledgments

**Project concept and requirements:** Muhammad Rehan Saghir (MRS LifeOS). Application source and documentation prepared with ChatGPT assistance. No third-party project is implied to endorse this application.

Thank you to the maintainers and contributors of:

| Project | Contribution | Official source |
|---|---|---|
| Node.js | HTTP server, file I/O, built-in tests and crypto | https://github.com/nodejs/node |
| Ollama | Optional model runtime and local REST API | https://github.com/ollama/ollama |
| llama.cpp | Optional alternative text model runtime | https://github.com/ggml-org/llama.cpp |
| Microsoft Phi-4 Mini Instruct | Default text assistant model | https://huggingface.co/microsoft/Phi-4-mini-instruct |
| Z.ai GLM-OCR | Default OCR model | https://huggingface.co/zai-org/GLM-OCR |
| W3C, WHATWG, TC39 and browser implementers | HTML, CSS, JavaScript, IndexedDB, Web Crypto, SVG, service workers, print | https://www.w3.org/ ; https://whatwg.org/ ; https://tc39.es/ |

These communities make private, accessible, portable computing possible. Please support upstream contributors by reporting reproducible bugs, contributing documentation and code, acknowledging their work, and using official sponsorship options where provided. See the individual upstream repositories for support links.

No React, Vite, jsPDF, external charting, graph libraries or embedding models are bundled or used in this release; thanks are due to the actual tools above, not an invented dependency list. Browser smoke testing uses Playwright/Chromium externally, not shipped dependencies; their licenses are not MIT-only. AI weights are not bundled.
