# nym-node-autoupdate

<img align="right" width="120" src="docs/nymi.png" alt="Nymi">

A small, self-contained, **safe**, role-aware auto-updater for a Nym node under systemd.

It fires on a schedule (a systemd timer, hourly by default) and keeps the node current. For each
component, if a new stable release exists it downloads it, verifies it, swaps the binary, restarts
the service, and **rolls back automatically if the service does not come back healthy**. Between
releases it does nothing. It is designed to never leave a node down.

It also pairs with **Nymi**, a Telegram bot that pings you when your node updates, when a release
drops, when stake or stress moves, or when a node goes offline - and lets you force an update on
demand. See [Nymi (Telegram alerts)](#nymi-telegram-alerts) below. **The node never holds a bot token.**

## What it updates

- **`nym-node`** - the single binary that runs in any role (mixnode / entry-gateway / exit-gateway).
  Updating it covers every role; there is no separate "gateway binary". Source:
  `github.com/nymtech/nym` (tags `nym-binaries-v*`), SHA-256 verified against the release `hashes.json`.
- **`nym-bridge`** (the Nym QUIC Bridge) - **gateways only**. It is a separate component with its own
  release line, so the script updates it too, but only when `nym-bridge.service` is present on the host.
  Source: `github.com/nymtech/nym-bridges` (tags `v*`; up to 0.1.2 they were `bridge-binaries-v*`). Those releases ship no checksum
  file, so the bridge binary is verified by HTTPS + a smoke test rather than SHA-256, and swapped with
  the same backup/rollback machinery as `nym-node`. After the swap the bridge must listen on every port
  its config names (`nym-bridge --print-ports`, 0.3+), and a process of the unit must run the installed
  file, or it is rolled back. A mixnode has no bridge, so this step is skipped.
- **Operator notes -> actions** - before acting, the updater reads the current release's section of the
  operator changelog (`documentation/docs/content/operators/changelog.mdx`). The instructions in it are
  in practice of two kinds: run the network tunnel manager, and run the bridge setup. The updater does
  both, by role, with Nym's own scripts, as an operator would by hand. Anything else the notes list
  (config edits, placeholders like `<PORT>`, ansible variants) is never executed: it is sent to you as
  manual steps.
- **Network Tunnel Manager (NTM)** - where Nym runs it: **exit gateways and entry gateways with
  WireGuard**, never mixnodes ([Nym's role table](https://nym.com/docs/operators/orchestration/ansible)).
  The mode is read from the node's own API on every run. The notes say: take
  `network-tunnel-manager.sh` from `nymtech/nym` develop and run `complete_networking_configuration`.
  Nym's NTM sets up and tests both `nymtun0` and `nymwg` and stops when either is missing, so it is
  not run without both; you are told once.
  - **When it runs:** when that script gets a new commit upstream (2h old; NIP exit-policy votes arrive
    this way), or when the current release's notes ask for a re-run.
  - **How:** pinned to the commit, with the firewall snapshotted first.
  - **Checks after the run:**
    - the tunnel egresses (`nymtun0` on an exit gateway, `nymwg` on a WireGuard entry gateway) and
      nym-node is up;
    - the SSH port is let in;
    - the exit policy holds every port of the script's list (tcp and udp, v4 and v6);
    - the rules are saved for reboot.
  - **On failure:** the snapshot is restored, and that NTM commit is not retried until a newer one (or
    "Update now" in Nymi).
  - **Host firewall:** NTM drops inbound traffic it does not list. Where the INPUT policy was ACCEPT,
    services already listening on the host get an ACCEPT at the end of INPUT, so they stay reachable as
    before. `NTM_INPUT_POLICY=KEEP` in the config leaves the policy alone.
- **ufw on an entry gateway without WireGuard** - NTM does not run there, the host keeps ufw. As in
  Nym's deploy, the bridge and Lewes Protocol ports are opened in ufw when it is active: 4443/tcp,
  4443/udp, 4422/tcp, 443/tcp, 2222/tcp, 41264/tcp, 51264/udp. A port a ufw rule closes is left alone and reported.
  A port the operator allows only for some sources or an interface is not opened to everyone.
  `UFW_PORTS_ENABLED=0` in the config turns this off.
- **Bridge TLS/SSH** - **gateways with a bridge 0.3.0 or newer**. The notes ask to re-run the bridge
  setup.
  - **How:** the updater runs Nym's `quic_bridge_deployment.sh` from develop (pinned to its commit)
    non-interactively, for the installed bridge release. That script installs the bridge package and
    adds the TLS (tcp/4443) and SSH (tcp/4422) transports; for bridge 0.4 also TLS on tcp/443 (unless
    nginx is set to use 443) and SSH on tcp/2222.
  - **Backup first:** `/etc/nym`, the nym-node config, the bridge binaries and the unit drop-in.
    `Restart=always` is set before the script runs.
  - **Checks after the run:**
    - the bridge is up on every port;
    - the QUIC key is unchanged;
    - TLS and SSH are published, every published TLS and SSH port answers with its published key,
      and the host firewall lets each of those ports in;
    - `transports` (read by older apps) is still QUIC only.
  - **On failure:** everything in the backup is put back and the bridge restarted. The installed
    package stays registered with dpkg.
  - nym-bridge 0.3 stops QUIC too, exiting 0, when TLS or SSH fails; `Restart=always` brings it back.
  - It runs again only when the bridge release or the setup script changes. A new setup script is run
    once it is `NYM_NTM_MIN_AGE_HOURS` old, like NTM, so a port Nym adds to both in one commit is let in
    by the NTM step first. A setup that failed is tried once more after the updater itself is updated.
    `NYM_BRIDGE_CFG=0` keeps it off.

- **`nym-api`** (validator API / ecash signer) - **only if `nym-api.service` exists**, with or without
  a nym-node on the same box. Same source, SHA-256 check, soak delay and hourly run as `nym-node`
  (right after it on a box with both). After the restart the API must answer its health endpoint,
  report the new build version, and an ecash signer must still have its keys; otherwise it rolls back.
  It is never restarted while a DKG ceremony is running. Its own state: `api_last_tag`, `api_failed_tags`.

The script detects the node's role automatically; you do not configure it per role.

## Why it is safe

- **Checksum verified** - the downloaded `nym-node` binary is checked against the SHA-256 published
  in the release's `hashes.json` before it is ever installed; a mismatch aborts with no changes, and
  a missing checksum makes it refuse to install (override with `NYM_ALLOW_UNVERIFIED=1`). Note this is
  an **integrity** check (catches corruption/truncation/partial tampering), not an authenticity one:
  Nym's `nym-binaries-v*` line ships no signatures, so trust still reduces to "GitHub and the nymtech
  release account are uncompromised" - the same assumption as a manual install.
- **Smoke tested** - the new binary must run `--version` successfully before it is installed.
- **Automatic rollback** - after restart the service must be on the new version and stay `active`
  for `HEALTH_STABLE` (60s) without a restart, within `HEALTH_MAX` (180s). One crash that systemd's
  own `Restart=` recovers from is tolerated (a gateway can exit at startup on a transient chain RPC
  error, old and new versions alike); a crash loop is not. If the check fails it restores the
  previous binary and verifies it the same way. A release that fails is retried once on a later run,
  then left alone (until you clear it), so it cannot churn-restart your node forever.
- **Backups kept** - the previous binaries are kept under `/var/lib/nym-autoupdate/backups`.
- **Minimal downtime on success** - when the new binary is healthy the only downtime is the
  stop -> copy -> start window (a couple of seconds); all download/verify work happens before the
  service is touched. A gateway nym-node is stopped with SIGKILL, because its graceful shutdown
  stalls for 3-4 minutes (measured on every gateway stop we have); mixnodes stop gracefully.
  On a *failed* swap the node can be down for up to `HEALTH_MAX` (~3 min) until the health check
  gives up and the rollback restores the old binary - bounded, but not "a couple of seconds".
- **Quiet gate (mixnodes)** - a mixnode is restarted only while it carries almost no traffic: out of
  the active set, after the leftover traffic has drained. The node's own metrics
  (`/api/v1/metrics/mixing`) must show fewer than `QUIET_PPS` (10) packets/s; otherwise the update
  waits for a later hourly run. In the active set a mixnode moves thousands of packets/s, out of it
  about one. The traffic is checked again right before the stop, in case an epoch changed during
  the download. Exceptions, on purpose: after `QUIET_MAX_HOURS` (48h) of waiting for the same release
  it updates anyway; if the node gives no fresh metrics the gate does not block; pressing "update
  now" in Nymi skips the gate. Gateways always have clients, so for them the gate is off by default
  (`QUIET_GATE=on` to force it). The settings live in `/etc/nym-node-autoupdate.conf` (the timer
  does not see `NYM_*` variables; `install` writes them into the config and keeps them on re-install).
- **Soak delay** - a release younger than `MIN_AGE_HOURS` (default 2h) is not adopted yet, so brand-new
  releases are given time to settle. This is a delay, not yank-detection: it does not actively check
  whether a release was later pulled or demoted.
- **Single instance** - protected by `flock`, so overlapping runs cannot collide.

## Auto-detection + confirmation

The setup is per-host but you do not type anything by hand. At install time it detects from systemd:

- the unit - works with both `nym-node.service` and the templated `nym-node@<id>.service`
  (your nodes can be named differently on each server);
- the service user (`User=`, defaults to root);
- the binary path (from `ExecStart`, or resolved via `PATH` when the unit calls `nym-node` by name).

It then **shows you what it found and asks you to confirm**, and lets you **correct any field**
if detection got it wrong. Your answers are saved to `/etc/nym-node-autoupdate.conf`, which the
unattended hourly runs read - so there is no re-guessing later, and no surprises.

## Not root?

The updater needs root to replace the binary and manage systemd. If you run it as a non-root
user it **re-runs itself via `sudo`** (you just get a password prompt). When it swaps the binary
it **preserves the existing file's owner and mode**, so setups where `nym-node` is owned by a
dedicated service user keep working.

## Install

Copy the script to the server and run it (interactive):

```bash
chmod +x nym-node-autoupdate.sh
./nym-node-autoupdate.sh            # same as 'install'; will sudo itself if needed
```

It detects your setup, asks you to confirm/correct it, copies itself to
`/usr/local/sbin/nym-node-autoupdate.sh`, and installs + enables a systemd timer that runs hourly
(with up to 20 min random jitter, and `Persistent=true` so a run missed during downtime is caught
up). For unattended/batch installs across many hosts, set `NYM_ASSUME_YES=1` to skip the prompts
and accept the detected values.

See what it detected and the last known state (read-only, no root needed):

```bash
/usr/local/sbin/nym-node-autoupdate.sh status
```

Check by hand whether a newer release is available, **without installing anything**
(read-only, no root needed - safe to run any time):

```bash
/usr/local/sbin/nym-node-autoupdate.sh check
```

Example output:

```
nym-node   : up to date (1.33.0, nym-binaries-v2026.11-xynomizithra)
nym-bridge : UPDATE AVAILABLE -> v0.3.0   (last applied bridge-binaries-v0.1.2)
tunnel(NTM): nym-binaries-v2026.11-xynomizithra changelog has no tunnel/port changes
```

Check that the updater still matches how Nym publishes releases (tag prefixes, the operator-notes path,
NTM and its subcommands). One `ok` or `WARN` line per check. The hourly run does this by itself whenever
Nym publishes a nym-node or bridge release (prereleases too) and alerts only when the result changes:

```bash
sudo /usr/local/sbin/nym-node-autoupdate.sh doctor
```

Force an update check **and apply** right now (this is what the hourly timer runs):

```bash
sudo /usr/local/sbin/nym-node-autoupdate.sh run
```

Remove the schedule - both the update timer and the Nymi poll timer (leaves your binary and state untouched):

```bash
sudo /usr/local/sbin/nym-node-autoupdate.sh uninstall
```

## Nymi (Telegram alerts)

[**Nymi**](https://t.me/nyminodebot) is a companion Telegram bot that turns this updater into something
you watch from your phone. Link a node and Nymi tells you the moment it updates, rolls back, or goes
offline, plus release / stake / stress alerts and an on-demand `/status`. It also gives you a
`/update` button that force-updates the node **right now** instead of waiting for the hourly timer.
Most of its data comes from the [Nym node checker](https://nymcheckby.unclelem.uk), so Nymi is useful
even on nodes that don't run this updater. Full writeup:
[forum post](https://forum.nym.com/t/nymi-my-auto-updater-my-checker-and-a-3-year-old-mascot-walk-into-a-telegram-bot/2532).

Link this node to your Telegram (fresh installs also ask for your `@nick` at the end and do this for you):

```bash
sudo /usr/local/sbin/nym-node-autoupdate.sh link @yourtelegram
```

then open [@nyminodebot](https://t.me/nyminodebot) and press **Start** - it links the instant you do.

**How it stays safe.** The node **never holds the bot token.** On first link it generates its own
per-node secret (`/var/lib/nym-autoupdate/nymi_secret`, `0600`) and authenticates to the hub with it,
so only your node can drive its own `/update` or report a result - a stranger who knows your node's
public IP cannot. A lightweight ~45s timer (`nym-node-autoupdate-poll.timer`) is what lets the
`/update` button reach the node quickly; it only ever runs the same update the hourly timer would, and
nothing is ever pushed into your node - the node checks in and pulls the request itself. A check-in
carries the node's IP, its secret (in a header) and the updater version, nothing else.

## Configuration (environment variables)

| Variable             | Default | Meaning                                                       |
|----------------------|---------|---------------------------------------------------------------|
| `NYM_MIN_AGE_HOURS`  | `2`     | Ignore releases younger than this many hours.                 |
| `NYM_HEALTH_STABLE`  | `60`    | Seconds the service must stay up, with no restart, to pass the health check. |
| `NYM_HEALTH_MAX`     | `180`   | Seconds to wait for that before rolling back.                 |
| `NYM_STOP_MODE`      | `auto`  | `auto` = SIGKILL for a gateway nym-node, graceful otherwise; or `graceful` / `kill`. |
| `NYM_KEEP_BACKUPS`   | `3`     | How many previous binaries to keep.                           |
| `NYM_QUIET_GATE`     | `auto`  | `auto` = wait for an idle node on mixnodes only; `on` = on every role; `off` = never wait. Also settable as `QUIET_GATE=` in the config file. |
| `NYM_QUIET_PPS`      | `10`    | Packets/s below which the node counts as idle (`QUIET_PPS=` in the config). |
| `NYM_QUIET_MAX_HOURS`| `48`    | Update anyway after waiting this long for an idle node (`QUIET_MAX_HOURS=` in the config). |
| `NYM_NODE_HTTP`      | `http://127.0.0.1:8080` | Where nym-node's own HTTP API answers (metrics and roles). |
| `NYM_ASSUME_YES`     | `0`     | `1` skips the interactive confirmation (for batch installs).  |
| `NYM_NYMI_NICK`      | -       | Telegram `@nick` to link this node to Nymi during a batch install. |
| `NYM_NYMI_HUB`       | `https://nymcheckby.unclelem.uk/nymi` | Nymi hub endpoint base (advanced; leave as-is). |
| `NYM_API_MIN_AGE_HOURS` | same as `NYM_MIN_AGE_HOURS` | Soak delay for nym-api releases, written to the config at install (`API_MIN_AGE_HOURS`). |
| `NYM_API_UNIT` / `NYM_API_BIN` / `NYM_API_URL` | detected | Override the nym-api unit, binary, or the local URL it answers on (from `bind_address`). |
| `NYM_NTM_INPUT_POLICY` | `DROP` | NTM's `HOST_INPUT_POLICY`: `DROP` (its default) or `KEEP` (no inbound drop). `NTM_INPUT_POLICY=` in the config. |
| `NYM_NTM_BRANCH`     | `develop` | Branch the NTM and the bridge setup script are followed on (pinned to a commit each run). |
| `NYM_NTM_MIN_AGE_HOURS` | `2` | A new NTM commit is applied once it is this old. |
| `NYM_NTM_TIMEOUT`    | `900`   | Seconds for one NTM run. |
| `NYM_BRIDGE_CFG`     | `1`     | `0` = never touch the bridge configuration (TLS/SSH transports). |

## State and logs

- Config: `/etc/nym-node-autoupdate.conf` (`UNIT`, `BIN`, `SVC_USER`, `API_UNIT`, `API_BIN`, `API_URL`,
  `API_MIN_AGE_HOURS`) - edit by hand any time.
- State: `/var/lib/nym-autoupdate/` (`last_tag`, `failed_tags`, `api_last_tag`, `api_failed_tags`, `backups/`).
  NTM: `ntm_applied_ref` (the commit applied), `ntm_failed_ref` (a commit that failed and was rolled
  back; delete it to retry), `ntm_last_tag` (release whose notes were acted on). Bridge:
  `bridge_cfg_applied` ("<bridge release> <setup script commit>"), `bridge_cfg_failed` (the same plus
  the updater version).
- Logs: `/var/log/nym-autoupdate.log` and the system journal (`journalctl -t nym-autoupdate`).
- To retry a release that previously failed health check here: remove its line from
  `/var/lib/nym-autoupdate/failed_tags`.

## Alternative: cron instead of the systemd timer

If you prefer cron, skip `install` and add this one line (it still uses the script's internal
locking and rollback):

```cron
# /etc/cron.d/nym-node-autoupdate
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
17 * * * * root /usr/local/sbin/nym-node-autoupdate.sh run >/dev/null 2>&1
```

## Requirements

`bash`, `systemd`, `curl`, `jq`, `flock`, `sha256sum`, `cmp`, `timeout`. `jq` is **not** in a base
Debian/Ubuntu install and `curl` is often absent on minimal images, so install what's missing:

```bash
sudo apt-get install -y curl jq coreutils util-linux
```

The script **hard-fails loudly** (the systemd unit goes red) if a required command is missing, so a
missing dependency can never turn it into a silent no-op. Exit gateways additionally use
`iptables-save`/`iptables-restore` and (ideally) `netfilter-persistent` for the tunnel step; if those
are absent it **skips** the tunnel step rather than touching the firewall with no revert path. The
bridge step runs Nym's setup script, which needs `dpkg`, `openssl` and glibc 2.34+ (amd64), and a
system (not user) service.

Run `run`/`install` as root (it replaces the binary and manages systemd; it will `sudo` itself if
needed). `check`/`status` are read-only and need no root.

## Trust model (be aware before running as root)

- **nym-node** is SHA-256 verified against the release's `hashes.json` and **refuses to install**
  without a checksum. This is integrity, not authenticity (Nym ships no signatures) - trust still
  reduces to "GitHub + the nymtech release account are uncompromised", same as a manual install.
- **nym-bridge** ships no upstream checksum: updates are trusted on HTTPS + GitHub release integrity
  only (verified by a smoke-test, swapped with the same backup/rollback as nym-node).
- **NTM** (exit and WireGuard entry gateways) is fetched from the nym repo's **develop** branch, as the operator notes
  instruct, **pinned to the commit SHA** it resolves (never the branch name) and **run as root**.
  There is no upstream checksum or signature, so this trusts the integrity of the nym GitHub org and
  its develop branch, the same as running their documented tunnel setup by hand. Set
  `NTM_ENABLED=0` (or answer the install prompt) to opt out entirely.
- **Bridge setup** (gateways with a bridge 0.3+): Nym's `quic_bridge_deployment.sh` from develop,
  pinned to its commit, **run as root**. It installs the bridge release .deb (no upstream checksum)
  and edits `/etc/nym` and the nym-node config, exactly as when run by hand. `NYM_BRIDGE_CFG=0`
  opts out.
