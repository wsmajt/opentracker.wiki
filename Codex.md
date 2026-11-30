# Codex Provider

The Codex provider tracks usage limits for [Codex](https://github.com/openai/codex) / OpenAI via the official Codex CLI authentication. When CLIProxyAPI is configured, `fetch codex` also includes active proxy Codex accounts. See [[CLIProxyAPI]].

## Supported Plans

All OpenAI plans accessible through Codex CLI (Plus, Pro, Team, etc.) are supported.

## Authentication

Codex uses OAuth tokens from the official `codex` CLI. You have two options:

### Option 1: Codex CLI (Recommended)

```bash
opentracker login codex
```

This runs `codex login` interactively. After authentication completes:

```bash
opentracker fetch codex
```

### Option 2: Environment Variables

If you already have a Codex access token:

```bash
export OPENTRACKER_CODEX_ACCESS_TOKEN="your-access-token"
export OPENTRACKER_CODEX_ACCOUNT_ID="your-account-id"  # optional
opentracker fetch codex
```

### Token Storage

When using `codex login`, tokens are stored by the Codex CLI at:
```
~/.codex/auth.json
```

OpenTracker reads this file automatically. The `CODEX_HOME` environment variable is respected if set.

## Usage

### Fetch Usage Data

```bash
# Fetch current usage (Codex results bypass the usage cache)
opentracker fetch codex

# Force fetch (Codex does not use the usage cache)
opentracker fetch codex --force
```

### Example Output

```json
[
  {
    "provider": "codex",
    "usage": {
      "plan": "pro",
      "primary": {
        "usedPercent": 42,
        "remainingPercent": 58,
        "windowSeconds": 18000,
        "resetsAt": "2025-10-09T08:53:20Z"
      },
      "secondary": {
        "usedPercent": 10,
        "remainingPercent": 90,
        "windowSeconds": 604800,
        "resetsAt": "2025-10-15T12:00:00Z"
      },
      "creditsRemaining": 150.0,
      "updatedAt": "2025-10-09T03:53:20Z",
      "source": "codex-oauth"
    }
  }
]
```

## Output Fields

| Field | Type | Description |
|-------|------|-------------|
| `plan` | string | OpenAI plan type (e.g., `plus`, `pro`, `team`) |
| `primary` | object | Short-term rate limit window (typically 5 hours) |
| `secondary` | object | Long-term rate limit window (typically 7 days) |
| `creditsRemaining` | number | Current credit balance |
| `updatedAt` | string | ISO 8601 timestamp of when the data was fetched |
| `source` | string | Always `"codex-oauth"` |

### Rate Window Object

| Field | Type | Description |
|-------|------|-------------|
| `usedPercent` | integer | Percentage of limit used |
| `remainingPercent` | integer | Percentage of limit remaining |
| `windowSeconds` | integer | Length of the rate limit window in seconds |
| `resetsAt` | string | ISO 8601 timestamp when the window resets |

## Troubleshooting

### "Codex auth not configured"

Run `codex login` first, or set `OPENTRACKER_CODEX_ACCESS_TOKEN`.

### "Codex authentication expired or unauthorized"

Your token has expired. Run `opentracker login codex` again to refresh.

### "no such file or directory: codex"

The `codex` CLI is not installed or not in your PATH. Install it first:
```bash
npm install -g @openai/codex
```

## Account email

The local Codex result may include `accountEmail` when the usage response supplies it. Proxy Codex credentials that share a ChatGPT account ID, such as seats in the same Team or Business workspace, appear as separate results. `fetch codex` combines the local result with a proxy result only when the local account ID matches exactly one proxy credential whose account ID and auth index are unique and unambiguous. Shared or ambiguous matches keep the local and proxy results separate. When combining, OpenTracker adds the proxy email to the local result only if the local result has none. An existing local email is kept. `fetch all` uses the same matching rule but does not copy the proxy email to the local result.

An email is personal information and a display label, not a stable account ID. OpenTracker does not deduplicate accounts based on email. See [[CLIProxyAPI]] for combined and proxy-only output.

## Reset-credit details and reset actions

Codex usage may include `resetCredits.available` and `resetCredits.applicable`. If a count is missing, its value is unknown, not zero. Local Codex and CLIProxyAPI fetches both request credit details on a bounded, best-effort basis. A details count takes precedence when present, including zero. A failed details request does not block usage output or turn an unknown count into zero. The optional `credits` list contains available reset-credit details from the service, but may be capped and shorter than `available`. Each listed credit has an `expiresAt` value when known. It is `null` when the service says it does not expire, and omitted when expiry is unknown. For example:

```json
"resetCredits": {
  "available": 2,
  "applicable": 1,
  "credits": [
    {"expiresAt": "2026-11-01T12:00:00Z"},
    {"expiresAt": null}
  ]
}
```

See [[CLIProxyAPI]] for the explicit reset action and safety requirements.

### Reset target metadata

When a CLIProxyAPI Codex credential has one unambiguous, consistent account ID and auth index, its result may include `resetTarget` with `accountId` and `authIndex`. A matching local Codex result may include it only when OpenTracker verified that exact proxy account. The account ID is account data, not a credential or token. Output does not include the CLIProxyAPI management key or OAuth tokens.

OpenTracker omits `resetTarget` when the ID or index is missing, conflicting, duplicated, or otherwise unsafe to select. Do not infer a target from an email address or the result's position. This metadata identifies a candidate account; it does not prove that the upstream service will accept a reset.
