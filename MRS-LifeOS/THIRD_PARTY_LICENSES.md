# Third-party licensing and scope

The distributed application source is MIT (see LICENSE). `package.json` has zero npm dependencies; original HTML/CSS/JS/SVG and documentation are included. No third-party source, fonts, weights, binaries or browser runtime are vendored. Native platform APIs are standards, not MIT libraries.

Optional installed products, **not redistributed**:
- Node.js: MIT main license plus third-party notices: https://github.com/nodejs/node/blob/main/LICENSE
- Ollama: MIT main source license, dependencies subject to their own terms: https://github.com/ollama/ollama/blob/main/LICENSE
- llama.cpp: MIT main source license: https://github.com/ggml-org/llama.cpp/blob/master/LICENSE
- Phi-4 Mini Instruct: MIT model release: https://huggingface.co/microsoft/Phi-4-mini-instruct/blob/main/LICENSE
- GLM-OCR: MIT model release: https://huggingface.co/zai-org/GLM-OCR

Check installed runtime notices, model card and quantization/distribution terms before redistribution. GPU drivers, browsers, OS components, Node bundled dependencies, test tooling and potential future libraries can have non-MIT licenses. An MIT-only *entire* environment is not established. No paid or proprietary AI API required.

A release audit should inventory every included file and installed dependency, record versions and licenses and retain upstream notices when redistribution occurs. See `package.json` and `SBOM.json` for shipped source inventory scope.
