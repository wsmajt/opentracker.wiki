# OpenCode Provider

The OpenCode provider tracks usage limits for [OpenCode](https://opencode.ai) AI service.

## Supported Plans

| Plan | Command | Description |
|------|---------|-------------|
| Go | `opencode-go` | Go plan usage windows (rolling / weekly / monthly) |
| Zen | `opencode-zen` | Zen pay-as-you-go billing (credits and balance) |

## Authentication

OpenTracker uses browser cookies for authentication. The `login` command can automatically import them.

### Automatic Cookie Import (Recommended)

```bash
opentracker login opencode
```

This will:
1. Open `https://opencode.ai/console/login` in your browser
2. Wait for you to log in
3. Scan browser profiles for an OpenCode session and verify the imported session
4. Save the new cookies and detected workspace ID, replacing the previous account
5. Clear cached Go and Zen usage so the next fetch uses the new account

If workspace detection fails and you press Enter at the manual workspace prompt, the login is cancelled without replacing the current account. If multiple browser profiles are logged in, `--verbose` shows which profile was selected; the first valid profile is used.

**Supported browsers:** Chrome, Firefox, Zen Browser, Chromium, Edge, and more.

### Verbose Mode

If automatic import fails, use `--verbose` to see detailed scanning output:

```bash
opentracker login opencode --verbose
```

This shows which browsers were checked and why cookies were or weren't found.

### Cookie Storage

Cookies are stored as an **unencrypted Netscape-format file** at `~/.config/opentracker/opencode-cookies.txt`. OpenTracker restricts the config directory to `0700` and the cookie file to `0600`, including when updating files from older installations. These permissions protect against other local users, but do not encrypt the file or protect it from processes running as your user. Secure home-directory backups accordingly.

### Manual Cookie Export (Fallback)

If automatic import doesn't work:

1. Log in to [OpenCode](https://opencode.ai) in your browser
2. Export cookies in **Netscape format** to:
   ```
   ~/.config/opentracker/opencode-cookies.txt
   ```
3. Use browser extensions like "Export Cookies" for Firefox/Chrome

## Usage

### Fetch Usage Data

```bash
# Fetch current usage (cached for 90 seconds)
opentracker fetch opencode-go

# Force refresh (skip cache)
opentracker fetch opencode-go --force
```

### Example Output

Go plan (`opencode-go`) reports the three usage windows. `windowMinutes` is the number of minutes until the window resets:

```json
[
  {
    "provider": "opencode-go",
    "usage": {
      "rolling": {
        "usedPercent": 35,
        "resetsAt": "2026-05-14T23:46:05Z",
        "windowMinutes": 175
      },
      "weekly": {
        "usedPercent": 38,
        "resetsAt": "2026-05-18T00:00:00Z",
        "windowMinutes": 4509
      },
      "monthly": {
        "usedPercent": 41,
        "resetsAt": "2026-05-22T19:18:53Z",
        "windowMinutes": 11442
      }
    }
  }
]
```

Zen plan (`opencode-zen`) reports billing data. Micro-cent amounts (1 USD = 1e8 micro-cents) are kept as raw strings and also exposed as dollars:

```json
[
  {
    "provider": "opencode-zen",
    "usage": {
      "billingMode": "prepaid",
      "mode": "pay-as-you-go",
      "balanceMicroCents": "0",
      "balanceDollars": 0,
      "creditLimitMicroCents": null,
      "availableMicroCents": "0",
      "availableDollars": 0,
      "canPurchaseCredits": true,
      "canEnableAutoRecharge": true,
      "canEnrollInPrepaid": false
    }
  }
]
```

## Troubleshooting

### "no OpenCode session cookies found"

- Make sure you're logged in to OpenCode in your browser
- Try with `--verbose` to see which browsers were scanned
- If using Chrome on Linux, cookies may be encrypted — try Firefox or Zen Browser

### "session expired or no usage data found"

Your cookies have expired. Run `opentracker login opencode` again to refresh them.

### "opencode workspace not set"

Run `opentracker login opencode` to auto-detect your workspace. If detection fails, you can manually provide your workspace ID when prompted.
