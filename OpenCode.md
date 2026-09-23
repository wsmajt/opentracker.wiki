# OpenCode Provider

The OpenCode provider tracks usage limits for [OpenCode](https://opencode.ai) AI service.

## Supported Plans

| Plan | Command | Description |
|------|---------|-------------|
| Go | `opencode-go` | Go plan usage windows (rolling / weekly / monthly) |
| Zen | `opencode-zen` | Zen pay-as-you-go billing (credits and balance) |

## Authentication

OpenTracker authenticates with the OpenCode `__Host-console_session` browser cookie. Login imports it and verifies the account's workspaces against OpenCode's console API.

### Automatic Cookie Import (Recommended)

```bash
opentracker login opencode
```

This will:
1. Open `https://opencode.ai/console/login` in your browser
2. Wait for you to log in
3. Import the `__Host-console_session` cookie and request `GET https://opencode.ai/console/api/orgs` to verify available workspaces
4. Automatically select the workspace if exactly one is returned; if there are several, show a numbered choice
5. Save the cookie and selected workspace in the OS keyring, update the workspace and keyring credential ID in config, and clear cached Go and Zen usage

If workspace verification fails or you cancel the workspace choice, the login does not replace the current account. If multiple browser profiles are logged in, `--verbose` shows which profile was selected; the first valid profile is used.

**Supported browsers:** Chrome, Firefox, Zen Browser, Chromium, Edge, and more.

### Verbose Mode

If automatic import fails, use `--verbose` to see detailed scanning output:

```bash
opentracker login opencode --verbose
```

This shows which browsers were checked and why cookies were or weren't found.

### Secure Cookie Storage

OpenTracker stores versioned cookie and workspace data in your operating system's keyring; `config.json` stores the workspace and the keyring credential ID, not the session cookie. On Linux, a desktop Secret Service keyring must be available and unlocked. If the keyring is locked or unavailable, login/fetch reports an error: OpenTracker does not fall back to storing cookies in plaintext.

Keyring storage is safer than a plaintext file, but it is not protection from malware or other processes running as your logged-in user, which may be able to access your session or keyring.

Older installations may have a plaintext Netscape cookie file. OpenTracker migrates it only if its session is confirmed against the workspace list returned by OpenCode. The old file is removed only after the keyring record and config have both been verified. If migration cannot be completed (for example, the keyring is locked), resolve the keyring issue and retry; the plaintext file is not used as a fetch fallback.

If automatic browser import fails, sign in to OpenCode in a supported browser and retry `opentracker login opencode --verbose`. Do not manually export or place cookies in a Netscape file; that is not a supported login method.

## Usage

### Fetch Usage Data

```bash
# Fetch current usage (cached for 90 seconds)
opentracker fetch opencode-go

# Force refresh (skip the 90-second usage cache and validate keyring credentials)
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

After signing in again in a supported browser, retry `opentracker login opencode --verbose`.

### Keyring locked or unavailable

Unlock or enable your OS keyring (on Linux, the desktop Secret Service), then retry login or fetch. OpenTracker intentionally does not use a plaintext-cookie fallback. If needed, sign in again in a supported browser and run `opentracker login opencode` to replace the saved credential.

### "session expired or no usage data found"

Your cookies have expired. Run `opentracker login opencode` again to refresh them.

### "opencode workspace not set"

Run `opentracker login opencode` while signed in to the intended OpenCode account. Workspace IDs must be returned and verified by the console API; there is no manual-ID override.
