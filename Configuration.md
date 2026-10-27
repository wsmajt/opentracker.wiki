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
      "workspace": "your-workspace-id",
      "credentialId": "keyring-credential-id"
    }
  }
}
```

## Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `providers` | object | Yes | Map of provider configurations |
| `providers.opencode` | object | Yes | OpenCode-specific config |
| `providers.opencode.workspace` | string | Set by login | Verified OpenCode workspace ID |
| `providers.opencode.credentialId` | string | Set by login | Required for keyring-backed use; identifies the credential record. Do not put cookies or tokens in config. |

Claude and Codex credentials are not stored in this OpenTracker config. Claude reads its own Claude Code OAuth credentials or `OPENTRACKER_CLAUDE_ACCESS_TOKEN`; see [[Claude]]. CLIProxyAPI's management key is stored in the OS keyring, while this config stores only its keyring credential ID. See [[CLIProxyAPI]]. Local OpenCode stats use the installed `opencode` CLI and do not need a provider entry. See [[LocalStats]].

## CLIProxyAPI credentials

Run `opentracker login cliproxyapi` to enter and verify the management key. OpenTracker stores the key in the OS keyring and records only a credential ID in `config.json`. The keyring must be available and unlocked. For automation, set `OPENTRACKER_CLIPROXYAPI_KEY`; it takes precedence over the saved key. See [[CLIProxyAPI]] for endpoint configuration and security requirements.

## OpenCode Credentials

Run `opentracker login opencode` to import the `__Host-console_session` cookie from a supported browser. Login verifies workspaces using OpenCode's console API. A single verified workspace is selected automatically; if multiple are available, choose one from the numbered list. The selected workspace and keyring credential ID are written to this config file; the versioned cookie and workspace record is stored in the OS keyring, not in `config.json` or a Netscape file.

The OS keyring must be available and unlocked. Linux requires a desktop Secret Service. Locked or unavailable keyrings produce an error; there is no plaintext fallback. Keyring storage does not protect against malware or other processes running as your user that can access your session/keyring.

On upgrade, a legacy plaintext Netscape cookie file may be migrated only if its session cookie is accepted and its workspace is confirmed by OpenCode's workspace list. The old file is removed only after both the keyring record and config are verified. If the old workspace does not match the cookie session, sign in to the intended account and run login instead. See [[OpenCode]] for recovery and troubleshooting.

## Troubleshooting

### "session expired or no usage data found"

Sign in to OpenCode in a supported browser and run `opentracker login opencode` again. If the OS keyring is locked or unavailable, unlock/enable it first; OpenTracker will not fall back to a plaintext cookie file.

### "opencode not configured"

Run `opentracker login opencode` to create or update the workspace and keyring credential configuration.
