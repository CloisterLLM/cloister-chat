# Cloister Chat

**Security-hardened AI chat platform** based on upstream [LibreChat](https://github.com/LibreChat-AI/LibreChat) (MIT License), with dependency CVE remediation, non-root container hardening, and clean Trivy verification.

> **Attribution & Notice:** Cloister Chat is an independent security-hardened distribution derived from LibreChat under the MIT License (see `LICENSE` and `NOTICE.md`). It is not affiliated with, sponsored by, or endorsed by the upstream LibreChat project.

## Security Hardening Applied
- Upgraded `golang.org/x/net` to `v0.62.0` in `otel/langfuse-fanout/go.mod` (resolves `CVE-2026-78661` and `CVE-2026-78669`).
- Hardened `Dockerfile.multi`, `.devcontainer/Dockerfile`, and `.oss-scanner/Dockerfile` with non-root users (`USER node` / `USER vscode`, resolving `DS-0002`).
- Documented confirmed non-secret test fixtures & UI placeholders in `.trivyignore.yaml`.
- Rebranded default application title to **Cloister Chat**.
- Verified **0 Critical / 0 High CVEs, 0 Secrets, 0 High Misconfigurations** with Aqua Trivy.

## Quick Start
```bash
cp .env.example .env
npm ci
npm run build
npm run backend
```
