# OpenTracker Wiki

Welcome to the **OpenTracker** wiki. Use the links below to find provider and command documentation.

## What is OpenTracker?

OpenTracker tracks provider quotas, API balances, and spending. It can also fetch separate Codex and Claude accounts through CLIProxyAPI. See [[Providers]] for the supported services and [[Reports]] for subscription dates, normalized JSON, and optional history.

This documentation covers OpenTracker CLI `1.6.0`. Check `opentracker version` for your installed CLI and the [AUR package page](https://aur.archlinux.org/packages/opentracker-cli) for its published package version.

## Quick Links

- [[Configuration]] — Config file format, locations, and troubleshooting
- [[Providers]] — Provider system overview and how to add new ones
  - [[OpenCode]] — OpenCode provider details, login, and usage
  - [[Codex]] — Codex/OpenAI provider details, login, and usage
  - [[Claude]] — Claude Code OAuth usage and credential requirements
  - [[CLIProxyAPI]] — CLIProxyAPI management API and proxy accounts
- [[LocalStats]] — Local OpenCode token and session totals, separate from quota providers
- [[Reports]] — JSON reports, subscription dates, history, and diagnostics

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
