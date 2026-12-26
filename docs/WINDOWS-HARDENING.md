# Windows hardening and capability plan

This is the Windows derivative's integration checklist. It deliberately builds on upstream subsystems instead of replacing them. A feature is not considered active merely because it is documented here.

## 1. Safer Windows actions

Use the existing security capability policy, tool confirmation, audit log, rate limiter and file allow-list. Keep confirmation enabled for destructive actions, sending messages, publishing, account changes and purchases. Never grant broad filesystem or shell access by default. The assistant must have a visible stop/abort path for long-running desktop control.

**Baseline:** the upstream security layer already exposes tool confirmation, capability policies, audit logging and allowed directories. The Windows profile example keeps confirmations on.

## 2. Skill creation in isolation

New or AI-authored skills must be stored as drafts, reviewed, tested in an isolated workspace, and only then activated by the user. Do not allow generated skills to edit the core application, workflows, credentials, or security policy. Prefer the existing Docker/Wasmtime sandbox facilities; if the required sandbox runtime is unavailable, fail closed rather than silently executing unsandboxed code.

**Baseline:** upstream has a skill manager, dangerous-skill sandbox setting, Docker/Wasmtime sandbox options and skill CLI. A complete draft-review-approval lifecycle still needs end-to-end UI integration.

## 3. Cloud/local model selection

Keep provider selection in the existing intelligence/engine configuration. Local Ollama is the private/offline route once a model is installed. Cloud providers are optional and require the user's own key; requests sent to a cloud provider leave the PC. Do not silently switch from local to cloud, or from cloud to a different provider. Show provider/model and connection errors clearly.

**Baseline:** upstream supports local engines and cloud inference extras. The Windows setup should let the user choose; no model weights are bundled in the installer.

## 4. User-controlled memory

Use the existing persistent memory and memory-file facilities. Memory must be inspectable and editable, and the user must be able to disable memory injection, export it, and clear it. Never store API keys, passwords, authentication tokens or sensitive personal data as assistant memory.

**Baseline:** upstream already has memory APIs, memory files and a setting controlling memory context injection. Verify the desktop UI exposes clear/export controls before describing them as available.

## 5. Programming workspace

Use the existing code-agent/tool infrastructure with an explicitly selected workspace directory. Before writing, show the target path; before running code, use the sandbox; before committing or pushing, show the diff and require confirmation. GitHub/VS Code integration must use user-authorized access and never expose repository tokens to model prompts.

**Baseline:** upstream contains coding agents, file tools and GitHub-related integrations. A dedicated guided VS Code/Git workflow remains an integration task, not an automatic permission to modify arbitrary folders.

## 6. English, Russian and Tajik

The frontend now detects Russian and Tajik Cyrillic messages and adds a reply-language instruction when the configured response language is English. Explicit language choices in Settings take precedence. Tajik detection uses Tajik-specific Cyrillic letters; short Tajik sentences containing none of those letters may require selecting Tajik explicitly.

**Implemented in this derivative:** `frontend/src/lib/language.ts`, with unit tests in `frontend/src/lib/language.test.ts`.

## 7. Diagnostics and privacy

Use the existing doctor/diagnostic commands and security audit facilities. Diagnostic bundles must redact API keys, tokens, passwords, email addresses where possible, and private file contents. Never upload logs automatically. Ask before sharing a diagnostic bundle with a third party.

**Baseline:** upstream includes doctor commands, audit logging and credential-stripping utilities. A single desktop diagnostics screen and verified end-to-end redaction test still need integration.

## Windows example configuration

See [windows-safe.toml](../configs/ultron/examples/windows-safe.toml). It is an example, not an automatic override of an existing user's settings. Docker Desktop is required for the Docker sandbox; without it, keep sandbox-dependent execution disabled.
