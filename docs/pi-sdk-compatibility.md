## Pi SDK 1.8.0 compatibility

This package is verified with the frozen SDK versions:

- `@earendil-works/pi-agent-core`: `1.8.0`
- `@earendil-works/pi-ai`: `1.8.0`
- `@earendil-works/pi-coding-agent`: `1.8.0`
- `@earendil-works/pi-tui`: `1.8.0`

These exact versions are development and verification pins only. The public
`@earendil-works/pi-coding-agent` peer range remains `*`. The upstream
[Pi v1.8.0 release notes](https://github.com/earendil-works/pi/releases/tag/v1.8.0)
list three breaking changes, none of which affects this extension: it does not
call `getShellConfig()` (the smoke harness launches the pinned CLI directly
through PowerShell or `/bin/sh`), does not use `SessionManager` (the smoke
runs with `--no-session` in an isolated agent directory), and ships no
`models.json` entries that use the renamed OpenRouter image API. It registers
no tools and does not use TypeBox schemas; it only uses `ExtensionAPI` as a
type-only import, its runtime compatibility path uses Node APIs, and it does
not register Pi events, tools, or commands. No deprecated API used by this
extension needs replacement. The v1.8.0 smoke below verifies the extension
against the actual pinned host. The template baseline's verified Pi SDK 1.2.0
migration notes remain relevant historical context.

Pi 1.2.0 changes `before_agent_start` events to a `messageType` union; handlers
that read user-only fields should check for `messageType === "user"` first.
This extension does not subscribe to that event, so no code migration is
needed. The startup session-idle behavior changes documented by the baseline
also do not apply because this extension does not send messages during startup.

Run `npm run smoke:pi` to exercise the actual pinned Pi CLI and this extension.
`npm run ci` runs the harness, and the committed Windows run is recorded in
`docs/verification/pi-sdk-smoke.json` using `pi-sdk-behavior-v2`. It asserts
extension loading, the patch response, handled unsupported-signature behavior,
a second Pi process's reload response and clean exit, and the native shell
boundary (PowerShell on Windows, `/bin/sh` on POSIX). Each Pi probe has a
15-second deadline and records process exit.

The five lifecycle cases run the first graph in `lib/registry.ts`. Every further
registered graph needs its own graph-named happy path (for example
`happy_path_connect-1.7.0-pi-cursor-sdk-0.3.6`), and the harness fails before any
probe when a registry entry has no smoke case, so a new graph cannot land
unproven against the real Pi loader.

Verification is offline and does not invoke a model. Only the Cursor dependency
graph and target file are synthetic. The pinned Pi SDK/host process, extension
loader and code, dependency resolution, patch write/read-back, error handling,
process cleanup, and native shell are real. The smoke harness and contract tests
reject missing reload responses and other failed assertions.
