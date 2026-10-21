# Local OpenCode stats

`opentracker stats opencode` reports today's aggregate token count and session count from the installed OpenCode CLI. This is a local usage summary, not an OpenCode plan quota or a provider fetch.

```bash
opentracker stats opencode

# Run the command again instead of using cached stats
opentracker stats opencode --force
```

OpenTracker runs:

```text
opencode stats --json --standalone --days 0
```

The command has a 20-second timeout. The result is cached for five minutes, scoped to the local OpenCode profile and today's local date. The profile identity includes the home directory and the `XDG_DATA_HOME`, `OPENCODE_DATA_DIR`, and `OPENCODE_CONFIG_DIR` environment values. The cache lives under `~/.cache/opentracker`.

The JSON result has `source: "opencode-local"`, `period: "today"`, `totalTokens`, `sessions`, `updatedAt`, and a `range` with inclusive epoch-millisecond `from` and `to` values. `totalTokens` sums input, output, reasoning, and cache read/write token counts when OpenCode returns them.

OpenTracker does not read the OpenCode database or make network requests for this command. It delegates to the installed OpenCode CLI. That CLI may create or migrate its own database. Install OpenCode and make sure `opencode` is available on `PATH`. The result excludes cost, model, project, and session history details.
