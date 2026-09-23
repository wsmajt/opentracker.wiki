# Configuration

OpenTracker stores its configuration in a JSON file.

## Config File Location

```
~/.config/opentracker/config.json
```

## Format

```json
{
  "providers": {
    "opencode": {
      "workspace": "your-workspace-id"
    }
  }
}
```

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `providers` | object | Yes | Map of provider configurations |
| `providers.opencode` | object | Yes | OpenCode-specific config |
| `providers.opencode.workspace` | string | Yes | Your OpenCode workspace ID |

## Getting Your Workspace ID

1. Log in to [OpenCode](https://opencode.ai)
2. Go to your workspace dashboard
3. The workspace ID is in the URL: `https://opencode.ai/console/<workspace-id>/usage`

## Cookie Storage

Cookies are stored in Netscape format at:
```
~/.config/opentracker/opencode-cookies.txt
```

The `login` command automatically imports cookies from your browser. See [[OpenCode]] for details.

The cookie file is plaintext (not encrypted). OpenTracker sets the config directory to `0700` and the cookie file to `0600`; protect backups of your home directory as well.

## Troubleshooting

### "session expired or no usage data found"

Run `opentracker login opencode` again to refresh your cookies.

### "opencode not configured"

Create the config file with your workspace ID or run the tool once — it will prompt you.
