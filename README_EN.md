<div align="center">

# AI Setup Hub

Open-source setup guide for a new Mac or Windows PC covering Clash Verge Rev, CC Switch, Codex, and OpenClaw with SHA-256 verified downloads.

[中文](README.md) | **English**

<p><a href="https://github.com/91vrvd/ai-setup-hub/releases/latest"><b>View Latest Release (v0.1.0)</b></a></p>

</div>

---

## Features at a Glance

A login-free open-source bootstrap portal for new computers bringing together: **offline Clash Verge Rev installation packages for restricted networks** (supporting subscription URLs & YAML), **direct setup paths for CC Switch, official Codex (leaving auth & model settings untouched), and OpenClaw (single-agent + DeepSeek + auto-start Gateway)**, **support for macOS 12+ (Apple Silicon / Intel) & Windows 10/11 (x64 / ARM64)**, **mandatory SHA-256 verification on official installers**, **automatic pre-change config backups & redacted failure logs**, and **strictly local handling of API keys and proxy configs**.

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
