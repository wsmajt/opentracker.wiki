# OpenTracker Wiki

Welcome to the **OpenTracker** wiki! This is the central documentation hub for the project.

## What is OpenTracker?

OpenTracker tracks provider quotas for **OpenCode**, **Codex**, and **Claude Code**. It also has a separate `stats opencode` command for local OpenCode token and session totals. Local stats are not provider quota data.

The current test release is `1.5.0-beta.1`. The AUR package `opentracker-cli` is currently at `1.5.0beta1-1`, replacing the stable package version while the beta is tested. The planned stable release is `1.5.0`.

## Quick Links

- [[Configuration]] — Config file format, locations, and troubleshooting
- [[Providers]] — Provider system overview and how to add new ones
  - [[OpenCode]] — OpenCode provider details, login, and usage
  - [[Codex]] — Codex/OpenAI provider details, login, and usage
  - [[Claude]] — Claude Code OAuth usage and credential requirements
- [[LocalStats]] — Local OpenCode token and session totals, separate from quota providers

## Quick Start

```bash
# Build from source
git clone https://github.com/wsmajt/opentracker.git
cd opentracker
make build

# Login to OpenCode (auto-imports cookies!)
opentracker login opencode

# Or login to Codex
opentracker login codex

# Check existing Claude Code OAuth credentials
opentracker login claude

# Fetch usage data
opentracker fetch opencode-go
opentracker fetch codex
opentracker fetch claude

# Read local OpenCode totals, not provider quota data
opentracker stats opencode
```

## Resources

- [GitHub Repository](https://github.com/wsmajt/opentracker)
- [AUR Package](https://aur.archlinux.org/packages/opentracker-cli)
- [Issues & Bug Reports](https://github.com/wsmajt/opentracker/issues)
