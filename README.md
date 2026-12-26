# WhatsApp plugin for Switchboard

WhatsApp direct and group chats for [Switchboard](https://github.com/tader/switchboard): read synced messages, send text, quote a message, add/remove a reaction, and vote in an existing poll. Uses a pinned [whatsmeow](https://github.com/tulir/whatsmeow) linked-device client. No browser automation, WhatsApp Business account, or separate GOWA server is required.

## Install and link

Install `tader/switchboard-plugin-whatsapp` from folder `plugins/whatsapp` on the instance that owns the session. Use Switchboard with isolated background device programs. Read the [setup guide](plugins/whatsapp/docs/setup.md).

### Approve the local program

**This external program runs with the full permissions of the server account.** It can access files and credentials, communicate over the network and store private session data. The isolated plugin worker only describes the service. Switchboard starts an approved program for each owner as needed.

1. Review the matching release checkout, program scripts and runtime independently. Use a protected location outside the installed plugin folder. Support requires Node 24 and macOS or glibc Linux on x64 or ARM64.
2. Run `node scripts/prepare-device.mjs NEW_DIRECTORY LOCAL_USER_ID read SHA256` from the checkout. Supply the verified digest of the platform executable for this release. The script downloads the matching release and checks the bytes. Alternatively append a fifth argument with the path to a local standalone executable and supply that file's digest. Use `write` instead of `read` only if you intend to allow sending and other changes.
3. Independently review the resulting files and digest. Add the printed entry to the `bridges` array of `isolated-private/plugin-resources.json` in the data directory. Restrict changes to administrators. For Docker, prepare the program for the container's platform and make it available at its canonical path inside the container.
4. Approve the matching plugin actions in Switchboard. Connect with read access first. To enable writes, approve them in the host policy and plugin review and explicitly select read and write on the connection.
5. For upgrades use a fresh program directory, verify the new digest and replace the old approval. Keep the existing session data, cache and receipts. Stop before replacing files in use. Removing approval interrupts the program. Independent processes can survive and previously issued writes may still complete.

### Existing linked devices

Back up the data directory and secret key while stopped. Keep the connection, profile and write receipts. Follow Switchboard’s offline migration procedure for each independent connection. The `device` section pins the new plugin package `digest`, the local program `sha256`, the original `access` level and `method: linked-device-qr` with `mode: qr` or `method: linked-device` with `mode: phone`. Reopen with the same account and verify a read before sending anything. Keep the old connection if any migration check fails.

For the isolated integration test set `SWITCHBOARD_ROOT` to an installed current core checkout and run `node scripts/isolated.mjs`. The pinned legacy integration scripts exercise the previous adapter using disposable fixtures.

## Operations

| Operation                 | Purpose                                                         |
| ------------------------- | --------------------------------------------------------------- |
| `getWhatsAppStatus`       | Connection state and partial history-sync coverage              |
| `getWhatsAppCapabilities` | Supported features and selected access level                    |
| `getWhatsAppChat`        | One exact synced direct/group chat                             |
| `listWhatsAppChats`       | Paginated synced direct/group chats                             |
| `listWhatsAppMessages`    | Paginated cached messages without marking read                  |
| `getWhatsAppMessage`      | Message details, quote context and poll options                 |
| `sendWhatsAppMessage`     | Send text, optionally quoting a cached message                  |
| `reactWhatsAppMessage`    | Add/change a reaction; empty emoji removes it                   |
| `voteWhatsAppPoll`        | Replace selected poll options; an empty list withdraws the vote |
| `requestWhatsAppHistory`  | Explicit asynchronous backfill request to the phone             |
| `getWhatsAppWriteStatus`  | Inspect durable write receipts without resending                |

Phone history sync and incoming events populate a local cache. It is **not a complete server-side archive**; all history pages report `coverage=synced_cache_only`. The linked phone controls which older messages it supplies. Quotes, reactions and votes use exact message IDs and original sender metadata from that cache. Voting additionally needs the original poll encryption key; missing keys fail explicitly. Poll totals, media download/upload, edits, deleting messages, calls, status broadcasts and newsletters are outside this version. Media messages expose type/caption only. Disappearing and view-once content is represented as restricted metadata and its body is not archived by this plugin.

Writes require an idempotency key. Accepted writes replay their receipt; conflicting content and uncertain outcomes do not resend. Reading, replying, reacting and voting never automatically send read receipts. [API examples and recovery](plugins/whatsapp/docs/operations.md).

## Activity previews

The isolated service does not register activity output previews. Protect audit data and any session backups.

## Local and remote use

Run on your laptop or pair directly on a remote Switchboard. To access a laptop-owned connection remotely, use Switchboard's normal **Peers → Share connection** flow. Operations run on the owner; WhatsApp session keys and message cache stay there. This plugin deliberately does not export a linked-device session as an authentication source. A session must not be opened concurrently by two Switchboard instances.

This is an unofficial linked-device integration, subject to WhatsApp protocol changes and account policies. Disconnect it from the phone's Linked devices screen when you want to revoke the linked device.

## Shared Messaging contract (staged)

The optional provider-independent Messaging v1 API and durable native change feed
are documented in [the contract guide](plugins/whatsapp/docs/contracts.md). They
require the staged core from [Switchboard #40](https://github.com/tader/switchboard/pull/40)
and the helper built from this revision. Existing APIs remain available. The core
feature remains disabled by default; no live account is used in conformance tests.

## Development

```sh
npm ci
npm run check
npm test
npm run test:bridge
npm run build:bridge
SWITCHBOARD_ROOT=/path/to/switchboard npm run integration
SWITCHBOARD_ROOT=/path/to/staged-contract-core npm run integration:contracts
```

Go 1.27.2 builds the helper with pure-Go SQLite. `npm run build:bridge` writes `.local/whatsapp-bridge`; set the plugin's helper path to that absolute file when developing. Native tests use a temporary local device store and real poll encryption without connecting to WhatsApp. The integration suite exercises the actual Switchboard installer, plugin manager, pairing flow, proxy, discovery, persistence and restart with a fixture account, plus offline startup of the real helper. Live pairing and message delivery have not been validated.

Release Please opens a version/changelog PR after releasable conventional commits reach `main`. It updates the package, lockfile, plugin manifest and helper version together. Review and merge that PR; its push to `main` triggers the existing release workflow, which tests the code, cross-builds four helper binaries and publishes them with `sha256sums.txt` under `v<version>`. Release Please itself does not publish releases. Bot-created release PRs receive the required checks through an explicit workflow dispatch that verifies the expected head revision before testing. After successful publication, the publisher marks the release PR as tagged so future release PRs can proceed. Failed publication leaves it pending; rerun the publishing workflow after resolving the failure. Repository Actions settings must allow GitHub Actions to create pull requests. The workflows use the built-in `GITHUB_TOKEN`; merging a release PR is the trigger, rather than a bot-created tag.

The default executable download is pinned to the installed plugin version; it never executes an unverified latest release. Plugin folders remain self-contained. Third-party components and licensing are recorded in [NOTICE.md](NOTICE.md).
