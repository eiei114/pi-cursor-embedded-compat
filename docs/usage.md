# Usage

## Explicit profile

Load the shim before `pi-cursor-sdk`:

```json
["--no-extensions", "-e", "npm:pi-cursor-embedded-compat@0.2.10", "-e", "npm:pi-cursor-sdk"]
```

The shim checks the four-package graph, resolves `@connectrpc/connect` through the Pi npm layout, and applies the registered transform before the first Cursor request. It does not register a provider or issue a retry.

## Outcome handling

The shim writes a `[cursor_compat]` record to stderr. Read the JSON after the prefix:

- `action` identifies a successful shim compatibility outcome: `patched`, `already_patched`, or `upstream_fixed`. These three are the only `action` values the shim can emit.
- `code` identifies a shim compatibility failure, not a provider-startup failure. On this path the shim logs the diagnostic and returns normally without aborting extension loading or making a request.
- `observedSha256` appears on failure records for a target the shim read: the 64-hex-character SHA-256 of the observed content. It tells a maintainer which content hash to register, and it does not prove that the provider started, failed to start, or handled a request. `resolution_failed` and `unsupported_graph` records have no target content to hash, so they omit the field.

When the shim left the target file untouched, expect either `upstream_fixed` (the resolved target already contains a registered safe signature) or a failure `code` such as `unsupported_graph` (the resolver refused the dependency graph). There is no separate action for "nothing to do".

For example, this synthetic record means the shim could not resolve a required package:

```text
[cursor_compat] {"source":"pi-cursor-embedded-compat","code":"resolution_failed","message":"required package could not be resolved: @cursor/sdk"}
```

No field in the record proves that the provider started, failed to start, or handled a request. The existing outer Multica routing policy still decides whether to reroute.
