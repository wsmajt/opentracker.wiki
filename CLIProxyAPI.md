# CLIProxyAPI

OpenTracker reads active Codex and Claude credentials from CLIProxyAPI's v8 management API and requests each account's usage through that API. It does not change proxy credentials or refresh their tokens.

## Login and configuration

Run `opentracker login cliproxyapi` in an interactive terminal. OpenTracker prompts for the management key without echoing it, checks the key with CLIProxyAPI, then stores it in the operating system keyring. The key is not written to `config.json` or shell history. Login requires an available, unlocked keyring.

For automation, set `OPENTRACKER_CLIPROXYAPI_KEY`. The environment variable takes precedence over the keyring entry. If no key is available, `fetch cliproxyapi` reports the login command and environment variable to use.

The default management URL is `http://127.0.0.1:8317`. Set `OPENTRACKER_CLIPROXYAPI_URL` to use another endpoint. OpenTracker permits HTTP only for loopback hosts. Remote hosts must use HTTPS. It does not follow redirects. Set the URL for both login and fetch when using a non-default endpoint.

## Fetch usage

```bash
# Fetch active Codex and Claude proxy accounts
opentracker fetch cliproxyapi

# Include proxy accounts with the local Codex result, when available
opentracker fetch codex

# Include proxy accounts with the local Claude result, when available
opentracker fetch claude
```

`fetch cliproxyapi` reads the v8 management credentials list and fetches usage for active Codex and Claude credentials. Codex credentials that share a ChatGPT account ID, such as seats in the same Team or Business workspace, remain separate results. Proxy results use `provider: "cliproxyapi"`; `accountProvider` identifies the upstream service. A result may include an account email and a Codex account ID. Email is personal information and a display label, not a stable identity. OpenTracker never uses email alone to deduplicate accounts.

An eligible Codex result may also include `resetTarget` with `accountId` and `authIndex`. OpenTracker emits it only when the ID and index resolve to a unique, consistent Codex account. It omits the selector if required values are missing, conflicting, duplicated, or otherwise unsafe. A matching local Codex result may include it when the local account ID matches that verified proxy account. The selector includes account data but no management key or OAuth token. Do not select an account by email or result position, and do not treat `resetTarget` as evidence that a reset is available.

`fetch codex` retains the local Codex result and appends proxy Codex results. OpenTracker combines a local and a proxy result only when the local account ID matches exactly one proxy credential whose account ID and auth index are unique and unambiguous. If the account ID is shared or the match is otherwise ambiguous, the local and proxy results stay separate. When combining, `fetch codex` copies the proxy email to the local result only when the local result has no email. It keeps an existing local email. `fetch all` uses the same matching rule, but does not copy an email onto the local result. `fetch claude` includes the local Claude OAuth result when credentials are configured, then appends proxy Claude results. The local Claude OAuth result has no account email; a proxy Claude result may include one if CLIProxyAPI returns it. CLIProxyAPI does not expose a reliable Claude account ID, so OpenTracker cannot deduplicate Claude accounts. Matching email addresses do not prove that two records belong to the same account.

Codex, proxy, and combined fetches bypass the usage cache. `fetch all` fetches proxy accounts once instead of repeating them through the Codex and Claude commands. It prints separate JSON arrays for provider groups, not one combined JSON document. OpenCode and local Claude fetches retain their existing cache behavior. Claude's local rate-limit cooldown still applies.

## Reset a Codex account

Use a `resetTarget` from `opentracker fetch cliproxyapi` to choose the account. Verify its `accountId` and `authIndex` against the intended account using your trusted CLIProxyAPI account list. Pass both values to the command:

```bash
opentracker reset codex --account '<authIndex>' --expected-account-id '<accountId>'
```

`--expected-account-id` is checked against the account resolved by CLIProxyAPI before confirmation and again before the reset request. A mismatch cancels the action. The prompt shows the full SHA-256 fingerprint of the account ID, not the ID itself. Verify the fingerprint and type `RESET` in the interactive terminal. Non-interactive use is rejected before a request is sent. This command does not reset a local Codex account, and fetch commands never reset usage.

The JSON result contains `status`, `operation_id`, and `windows_reset` when the service reports a count. It does not include the account ID, management key, or OAuth token. The operation may consume one reset credit. A completed reset is not retried automatically. To confirm a separate reset, pass the exact operation ID from the prior result with `--new <operation-id>` and confirm again. The ID must match the prior completed operation for that account.

OpenTracker writes a private local journal before sending the request. If the outcome is unknown, the journal remains unresolved and blocks another reset for that account. A failed cooldown cleanup also blocks another reset, because the credit may already have been consumed. Do not retry or delete the journal. Inspect the account and proxy, then seek manual assistance. This protection is local and does not carry across machines or separate state directories. Safe locking and durable journal support is available on Linux, macOS, FreeBSD, OpenBSD, NetBSD, and DragonFly BSD. Other platforms refuse reset actions. The Codex and CLIProxyAPI endpoints may change. Documentation and automated tests do not establish that a live upstream reset succeeds.

## Errors and security

OpenTracker writes successful results as JSON to stdout and per-account errors to stderr. Per-account errors use an account-list ordinal, not a credential name. If any account fails, the command exits with an error status after printing successful results. A CLIProxyAPI HTTP 429 response asks you to retry later.

Keep the management API key private. Keyring storage avoids plaintext files, but does not protect the key from malware or other processes running as the same user. Use HTTPS for remote endpoints and restrict access to CLIProxyAPI's management API. OpenTracker does not log the management key or put it in command arguments.
