# Ultron — Windows build

Windows-only derivative of [OpenUltron](https://github.com/codeWithNitish01/OpenUltron).

This repository preserves the upstream Windows desktop application, interface and capabilities while excluding Android-only source and the upstream author's CI workflows.

## Build
Use Windows 10/11, Node.js 22+ and the dependencies in `pyproject.toml` and `frontend/package.json`. The native Rust extension is compiled on GitHub Actions and bundled as a wheel; Rust and Visual Studio Build Tools are not required on the user's PC.

The first GitHub Actions run imports the upstream source and attempts a Windows desktop build. Downloadable installers appear under **Actions → Import OpenUltron Windows and build → Artifacts** if the build succeeds.

## Security notes
- Upstream attribution and Apache-2.0 license are retained.
- The upstream updater endpoint is disabled in this derivative.
- Do not enter API keys until you have reviewed the provider settings and local storage.
- Cloud AI providers necessarily receive the prompts sent to them; use a local provider for offline/private inference.
- A source import and successful build are not a complete security audit.
