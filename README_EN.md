<div align="center">

# AI Setup Hub

Open-source setup guide for a new Mac or Windows PC covering Clash Verge Rev, CC Switch, Codex, and OpenClaw with SHA-256 verified downloads.

[中文](README.md) | **English**

<p><a href="https://github.com/91vrvd/ai-setup-hub/releases/latest"><b>View Latest Release (v0.1.0)</b></a></p>

</div>

---

## Features at a Glance

A login-free open-source setup tool for new computers. It provides offline Clash Verge Rev packages for restricted networks (supporting subscription URLs and YAML), plus direct setup for CC Switch, official Codex (leaving auth and model settings untouched), and OpenClaw (single-agent + DeepSeek + auto-start Gateway). Supports macOS 12+ (Apple Silicon / Intel) and Windows 10/11 (x64 / ARM64). Official installers undergo mandatory SHA-256 checks, existing configs are backed up before changes, failure logs are redacted, and API keys and proxy configs are handled strictly locally.

**Included in v0.1.0**: macOS & Windows setup portal, offline Clash Verge Rev package builder, guided setup for CC Switch / Codex / OpenClaw, and SHA-256 verification.

## Scope & Safety

- Supports macOS 12+ (Apple Silicon / Intel) and Windows 10/11 (x64 / ARM64).
- API keys and proxy configs are processed locally only; existing configs are backed up before changes.
- Official installers are verified against SHA-256 checksums. Windows helper scripts have not yet been verified on real Windows hardware.

## Local Development

```bash
npm install
npm run dev
npm run build
```

Original scripts/code are MIT licensed; bundled third-party tools keep their own licenses ([Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev), [CC Switch](https://github.com/farion1231/cc-switch), [Codex](https://github.com/openai/codex), [OpenClaw](https://github.com/openclaw/openclaw)).
