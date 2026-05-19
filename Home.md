# OpenTracker Wiki

Welcome to the **OpenTracker** wiki! This is the central documentation hub for the project.

## What is OpenTracker?

OpenTracker is a lightweight CLI tool for tracking AI provider usage limits. It currently supports **OpenCode** and **Codex** with a modular architecture designed for easy extension.

## Quick Links

- [[Configuration]] — Config file format, locations, and troubleshooting
- [[Providers]] — Provider system overview and how to add new ones
  - [[OpenCode]] — OpenCode provider details, login, and usage
  - [[Codex]] — Codex/OpenAI provider details, login, and usage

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

# Fetch usage data
opentracker fetch opencode-go
opentracker fetch codex
```

## Resources

- [GitHub Repository](https://github.com/wsmajt/opentracker)
- [AUR Package](https://aur.archlinux.org/packages/opentracker-cli)
- [Issues & Bug Reports](https://github.com/wsmajt/opentracker/issues)
