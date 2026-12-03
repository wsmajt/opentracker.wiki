# Reports and diagnostics

This page covers OpenTracker `1.6.0`. See the [command guide](https://github.com/wsmajt/opentracker/blob/main/docs/commands.md) for examples and the complete output contract.

```bash
opentracker doctor --json
opentracker subscriptions all
opentracker fetch all --format normalized
```

- `doctor` checks installation, the keyring, and configured CLIProxyAPI access without printing keys or tokens.
- `subscriptions all` lists the reported OpenCode Go and Codex period dates. They are not confirmed payment dates. For Codex, five seats in one workspace can still share one subscription entry.
- `--format normalized` emits one versioned JSON document. It preserves successful readings on a partial failure and reports the failure separately. Ordinary `fetch` keeps its legacy format.
- Add `--record-history` to a normalized fetch to save a local reading, then run `opentracker history` to read it. Recording is opt-in. It keeps up to 14 days of measurements for verified local sources; unverified proxy sources are not recorded.

Local OpenCode token and session totals are documented separately under [[LocalStats]].
