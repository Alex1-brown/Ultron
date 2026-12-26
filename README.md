# Ultron — Windows build

Windows-only derivative of [OpenUltron](https://github.com/codeWithNitish01/OpenUltron).

This repository preserves the upstream Windows desktop application, interface and capabilities while excluding Android-only source and the upstream author's CI workflows.

## Build
Use Windows 10/11, Python 3.12, Node.js 22+, Rust stable and the dependencies in `pyproject.toml` and `frontend/package.json`.

The first GitHub Actions run imports the upstream source and attempts a Windows desktop build. Downloadable installers appear under **Actions → Import OpenUltron Windows and build → Artifacts** if the build succeeds.

## Security notes
- Upstream attribution and Apache-2.0 license are retained.
- The upstream updater endpoint is disabled in this derivative.
- Do not enter API keys until you have reviewed the provider settings and local storage.
- Cloud AI providers necessarily receive the prompts sent to them; use a local provider for offline/private inference.
- A source import and successful build are not a complete security audit.

## Windows safety and enhancements

See [the seven-part Windows hardening and capability plan](docs/WINDOWS-HARDENING.md) and the [conservative example configuration](configs/ultron/examples/windows-safe.toml). These are not a claim that every planned UI workflow is already implemented; the document distinguishes existing upstream capabilities from remaining integration work.
