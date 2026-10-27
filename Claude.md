# Claude Code provider

The Claude provider reads usage windows from the Claude Code OAuth endpoint. The endpoint is private to Claude Code and may change.

## Authentication

OpenTracker reuses an existing Claude Code access token. It does not launch Claude Code, refresh tokens, or write to Claude Code's credential files. When CLIProxyAPI is configured, `fetch claude` also includes active proxy Claude accounts. See [[CLIProxyAPI]].

The token source order is:

1. `OPENTRACKER_CLAUDE_ACCESS_TOKEN`, if the variable is set. This takes precedence over the credentials file. OpenTracker sends the token to the API, which determines whether it is accepted. A set but empty variable is an error and does not fall back to a file.
2. Claude Code's `.credentials.json` file. The default path is `~/.claude/.credentials.json`. `CLAUDE_SECURESTORAGE_CONFIG_DIR` selects a custom credentials directory before `CLAUDE_CONFIG_DIR`; either path is expected to contain `.credentials.json`.

The file must contain `claudeAiOauth.accessToken`. If present, `expiresAt` is a Unix timestamp in milliseconds and must be in the future. If `scopes` is present, it must include `user:profile`. `subscriptionType` is reported as the optional plan; `rateLimitTier` is used if `subscriptionType` is absent. Environment tokens have no local metadata, so the API validates their access.

Run `opentracker login claude` to check whether credentials are available. This command does not start an interactive login or change any credential or config file. If credentials are missing or expired, sign in again with Claude Code.

OpenTracker supports credentials from the file and the environment variable. It does not read macOS Keychain-only credentials. It does not handle refresh tokens.

## Fetch usage

```bash
# Fetch usage, using a successful result cached for 90 seconds
opentracker fetch claude

# Bypass the usage cache
opentracker fetch claude --force
```

Claude rate limits are handled separately from the usage cache. On HTTP 429, OpenTracker saves a cooldown for the active credential under `~/.cache/opentracker/claude-cooldowns`. It uses the server's `Retry-After` value when valid, or five minutes otherwise. The cooldown also blocks `--force`. Different access tokens have separate cooldown files.

## Output

Each result has `provider: "claude"`. Its `usage` object can include:

| Field | Meaning |
|-------|---------|
| `fiveHour` | Five-hour utilization window, with `windowSeconds` set to 18000 |
| `sevenDay` | Seven-day utilization window, with `windowSeconds` set to 604800 |
| `sonnet` | Seven-day Sonnet utilization, when returned by the API |
| `opus` | Seven-day Opus utilization, when returned by the API |
| `plan` | Subscription type or rate-limit tier from file credentials, when available |
| `updatedAt` | UTC time when OpenTracker parsed the response |
| `source` | Always `claude-oauth` |

Each returned window has `usedPercent`, `windowSeconds`, and `resetsAt` when the API supplies a valid reset time. Missing or null windows are omitted. The provider does not report billing amounts, account email, or other personal data.

## Limitations

- This uses a private Claude Code endpoint, not a documented public usage API. API behavior can change without notice.
- OpenTracker does not refresh expired tokens. Sign in again with Claude Code.
- A token without usage access can receive HTTP 401 or 403. Reauthenticate with Claude Code or use a token with the required access.
- macOS Keychain-only credentials are unsupported. Use a supported credentials file or set `OPENTRACKER_CLAUDE_ACCESS_TOKEN`.
- The current test release is `1.5.0-beta.4`. The AUR package `opentracker-cli` may lag behind this source release during beta testing. The planned stable release is `1.5.0`.
