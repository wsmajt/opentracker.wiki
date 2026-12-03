# Providers

OpenTracker uses a modular provider system. Each provider handles authentication and data fetching for a specific service. The `stats opencode` command is a separate local utility, not a provider and not a quota report. See [[LocalStats]].

## Available Providers

| Provider | Command | Description |
|----------|---------|-------------|
| OpenCode | `opencode-go` | OpenCode AI Go plan usage tracking |
| OpenCode | `opencode-zen` | OpenCode AI Zen pay-as-you-go billing tracking |
| Codex | `codex` | Codex / OpenAI usage via Codex CLI auth |
| Claude | `claude` | Claude Code OAuth usage windows |
| CLIProxyAPI | `cliproxyapi` | Codex and Claude accounts exposed by the v8 management API |
| OpenRouter | `openrouter` | Spending and limit for the configured API key |
| DeepSeek | `deepseek` | API balance by currency |
| z.ai Global | `zai` | Personal quota windows (experimental) |
| GitHub Copilot | `copilot` | Personal AI credit usage for the current UTC month |
| Kimi Code | `kimi` | Coding plan usage (experimental) |
| Cursor | `cursor` | Personal plan usage from `cursor-agent` (experimental, Linux) |

For setup, credentials, response examples, and which readings are supported, see the [provider reference](https://github.com/wsmajt/opentracker/blob/main/docs/providers.md). [[Reports]] describes the shared CLI formats.

## How Providers Work

Each provider implements the `Provider` interface:
- `Fetch()` — Downloads JSON with usage data
- `Parse()` — Extracts structured usage data
- `Name()` — Returns provider identifier

## Adding a New Provider

1. Create a new package under `internal/provider/<provider>/`
2. Implement the `provider.Provider` interface
3. Register the provider in `init()` using `provider.Register()`
4. Add parsing logic if needed

### Example Registration

```go
func init() {
    provider.Register("my-provider", func(cfg *config.Config) (provider.Provider, error) {
        return New(cfg)
    })
}
```

## Provider-Specific Documentation

- [[OpenCode]] — Login, cookie handling, plans
- [[Codex]] — Login, OAuth tokens, usage fetching
- [[Claude]] — Claude Code OAuth token reuse, usage windows, and limits
- [[CLIProxyAPI]] — Management key setup, proxy Codex and Claude accounts, and fetch behavior
