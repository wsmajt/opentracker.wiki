# OpenTracker Wiki

Welcome to the **OpenTracker** wiki! This is the central documentation hub for the project.

## What is OpenTracker?

OpenTracker tracks provider quotas for **OpenCode**, **Codex**, and **Claude Code**. It can also fetch Codex and Claude accounts exposed by CLIProxyAPI's management API. The separate `stats opencode` command reports local OpenCode token and session totals, not provider quota data.

The current test release is `1.5.0-beta.4`. The AUR package `opentracker-cli` may lag behind this source release during beta testing. The planned stable release is `1.5.0`.

## Quick Links

- [[Configuration]] — Config file format, locations, and troubleshooting
- [[Providers]] — Provider system overview and how to add new ones
  - [[OpenCode]] — OpenCode provider details, login, and usage
  - [[Codex]] — Codex/OpenAI provider details, login, and usage
  - [[Claude]] — Claude Code OAuth usage and credential requirements
  - [[CLIProxyAPI]] — CLIProxyAPI management API and proxy accounts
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

# Save a CLIProxyAPI management key in the system keyring
opentracker login cliproxyapi

# Check existing Claude Code OAuth credentials
opentracker login claude

# Fetch usage data
opentracker fetch opencode-go
opentracker fetch codex
opentracker fetch claude
opentracker fetch cliproxyapi

# Read local OpenCode totals, not provider quota data
opentracker stats opencode
```

## Resources

- [GitHub Repository](https://github.com/wsmajt/opentracker)
- [AUR Package](https://aur.archlinux.org/packages/opentracker-cli)
- [Issues & Bug Reports](https://github.com/wsmajt/opentracker/issues)
