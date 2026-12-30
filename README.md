# my-syncthing

Set up and watch a [Syncthing](https://syncthing.net) cluster from ONE config.

The config says which host is the hub, where it listens, which devices
exist and which folders go where. `my-syncthing --install` makes the host
it runs on match it; `my-syncthing` tells what Syncthing really does. It
syncs nothing itself -- Syncthing does, continuously.

Python 3.9+, standard library only. macOS and Linux.

## The shape of the cluster

- **One hub.** Only the hub listens on the network; every other host (a
  peer) listens on loopback and dials the hub at fixed addresses. Peers
  never sync with each other directly, so nothing syncs while the hub is
  down -- by design.
- **No phone home** (`PHONE_HOME=no`): global and LAN announce, relays, NAT
  traversal, usage reports, the upgrade check and crash reports are all
  switched off. Every address is fixed; no third party is contacted.
- **The config is the trust list.** The hub accepts only the devices the
  config names; a folder exists only on the hosts its `hosts=` names.

## Usage

    my-syncthing                    the short usage, then the status
    my-syncthing status             the status alone (one line per fact, the raw value beside it)
    my-syncthing disable [<FOLDER>] stop syncing a folder on THIS host (none: all folders)
    my-syncthing enable [<FOLDER>]  sync it again
    my-syncthing doctor [<FOLDER>]  why a folder is out of sync here (read-only)
    my-syncthing rescan [<FOLDER>|<PATH>]  rescan a folder (none: all), or one path in it
    my-syncthing restart            restart Syncthing here
    my-syncthing web                open this host's Syncthing web UI in the default browser
    my-syncthing check              the conditions, told through the alerts
    my-syncthing diag [<BLOCK>]     plan, folders, connections, devices, conflicts,
                                    errors, localchanged, ignores, config
    my-syncthing --install          this host as the config says
    my-syncthing --uninstall        its service and check agent (data and identity stay)

Modifiers: `-S` (show what would change, change nothing), `-Q` (only
conditions and errors), `-V` (more detail), `-D` (each REST call),
`--config <FILE>`. Admin: `--create-config [<FILE>]`, `--test-mail`,
`--export-cert`, `--version`, `--run-tests [<FILTER>]`. All of it: `my-syncthing --help`.

Exit: 0 healthy, 1 a condition holds (or `--install` needs the config
changed), 2 an error.

Whoever runs it -- root too -- reads the Syncthing of `SYNC_USER` (its home's
`Library/Application Support/Syncthing`), never one of its own; a folder's
`~/` is that home too. The web UI certificate's trust is judged and set only
in `SYNC_USER`'s own run (macOS keeps trust per user); `-V` says so.

Every run as a non-root user, a read-only verb's too, keeps the tool's zsh
completion current: it writes `~/.zsh/completions/_my-syncthing` when that
differs (then removes `~/.zcompdump*`, so zsh loads it), and once adds the
line `fpath=(~/.zsh/completions $fpath)` to `~/.zshrc`. `-S` writes none of it.

## The config

Shell syntax, sourced by `/bin/sh` -- so it may source a site file of its
own. The same file on every host. `my-syncthing --create-config` prints the
defaults with a comment on each key. The essentials:

    HUB=server
    HUB_ADDRESSES="tcp://192.0.2.10:22000 tcp://hub.example.org:22000"
    DEVICE_server=XXXXXXX-XXXXXXX-XXXXXXX-XXXXXXX-XXXXXXX-XXXXXXX-XXXXXXX-XXXXXXX
    DEVICE_laptop=...
    FOLDER_data="/srv/data hosts=server,laptop versioning=staggered:365d ignore=(?d).DS_Store,.git perms=ignore xattrs=off"
    SERVICE=agent                  # agent | daemon | none
    SERVICE_server=daemon          # the hub runs from boot
    ALERT_NOW="notify-send"        # at once:  <command> <subject> <body>
    ALERT_LATER="mail-me"          # once, if the condition still holds ALERT_DELAY later
    GUI_TLS=yes                    # the web UI over https on every host (empty: left as it is)

Hosts are named as `hostname -s` gives them, lower case, with anything a
shell variable name cannot hold as `_` (`My-Laptop` -> `my_laptop`).

Search order, first found wins: `$MY_SYNCTHING_CONFIG`, `--config <FILE>`,
`<DIR>/my-syncthing.conf` (or `<DIR>/my-syncthing`),
`~/.my-syncthing.conf`, `/etc/my-syncthing.conf`,
`/usr/local/etc/my-syncthing.conf` -- `<DIR>` is `CONFIG_SEARCH_DIR` in
`/LINKS/default/site.conf`, an optional file a site may provide (without it,
no `<DIR>` is searched). It is read, never run: plain `KEY="value"` lines, no
`$` or backquote. With no config found, the error offers where to write
one: `CONFIG_OFFER_DIR` first (with `CONFIG_OFFER_NOTE` beside it), then
`/etc` and `~`.

## --install

Each step reads first and changes only what differs, naming what and why;
a second run prints nothing to change.

1. **Syncthing** itself: on macOS through Homebrew (`brew install
   syncthing`); on Linux it asks for the distro package. A running
   Syncthing.app is refused: the service replaces it and uses the same
   config directory, so the device keeps its identity. The formula, not the
   app (cask `syncthing-app`), because: the app is a menu-bar program that
   starts its own Syncthing only when someone logs in at the screen, so it
   cannot be a hub's boot-time `daemon`; this tool runs and configures the
   service itself and needs the plain binary at a fixed path
   (`/opt/homebrew/bin/syncthing`); and every Mac runs the same build from
   the same source. The cost: Homebrew's binary is unsigned -- it needs
   Little Snitch rules of its own (written by `--install` as root), and each
   upgrade makes Little Snitch ask once whether the modified program is fine.
2. **Identity**: created on first start, never copied between hosts. A host
   the config does not know yet prints its `DEVICE_<host>=` line and the
   folders it is in no `hosts=` of, and stops -- that is how a new host
   introduces itself. Add the line, run `--install` on it and on the hub.
3. **Service** as `SYNC_USER`: `agent` -- a LaunchAgent / a systemd `--user`
   unit, while the user is logged in; `daemon` -- a LaunchDaemon with
   `UserName` / `syncthing@<user>.service`, from boot. A daemon needs root:
   `my-syncthing --install` run as root installs it, then again as the
   user. `none` -- something else starts Syncthing.

   Run as root, on any host, `--install` also writes the **Little Snitch
   rules** before the service starts, through
   [my-little-snitch](https://github.com/Tormen/my-little-snitch), so Little
   Snitch asks nobody: on the hub, any incoming connection to its syncthing
   (the peers come in from anywhere; Syncthing itself admits only the devices
   of its config); on a peer, outgoing to each `HUB_ADDRESSES` entry of the
   form `tcp://<name>:<port>` (an IP or a quic address is named as not
   covered). Owned by `SYNC_USER`, as Little Snitch's own alert writes them
   (else anyone). Without Little Snitch or my-little-snitch: one line, skipped.
4. **Settings** by role: listen addresses, the phone-home switches (as
   switches -- an emptied list comes back as `default`; STUN keep-alive
   too), no browser, and the web UI's TLS when `GUI_TLS` says.
5. **Devices**: on the hub every device of the config, on a peer the hub;
   folders are never accepted automatically.
6. **Folders** this host is named in, with their options and `.stignore`. A
   new folder is added paused, gets its ignores, then starts (if `--install`
   stops in between, `state.json` records it so the next `--install` finishes
   starting it; a folder paused by `disable` or in Syncthing stays paused). On a peer,
   one whose directory already holds data starts **receive-only**: it sends
   nothing until its first scan is done and nothing differs from the hub's
   copy; the next `--install` then makes it send-and-receive, or says how
   many local changes keep it receive-only (`diag localchanged`). The hub
   starts send-and-receive: its copy is the reference the peers compare
   with -- were it receive-only too, nobody would send. A folder Syncthing
   already has at ANOTHER path is refused, both paths named: moving a
   synced folder is a decision for a person.
7. **The check agent**, every `CHECK_INTERVAL`.

   On macOS every launchd job of steps 3 and 7 starts in
   [my-load](https://github.com/Tormen/my-load)'s CPU budget when `my-load`
   is on the PATH `--install` runs with: `my-load run --cores 0 --priority 9
   <label> -- <command>`, which becomes the command in the same pid. It
   waits only while the budget is overrun or a run of priority 9+ is ahead,
   and counts what it really uses. Without my-load: the command alone. Each
   written job says which. The Syncthing service plist uses `ProcessType
   Standard` (not `Background`, which throttles CPU and disk I/O behind
   lower-priority batch jobs); Syncthing's own `setLowPriority` (`nice` +9)
   still yields to interactive apps.
8. On a peer: the first connection to the hub, waited for up to
   `CONNECT_WAIT`; if none comes, a warning names the addresses dialled and
   the hub's listen ports to check in its firewall.

A device ID that is another host's in the config is refused: a copied
Syncthing config. Each host needs its own identity.

A NEW server: set `HUB=<new name>` and its addresses; every peer's next
`--install` dials it.

## Folder options

- `versioning=staggered:<N>d` keeps, on each device, what OTHER devices
  replace or delete -- a local change is never archived by Syncthing -- so
  a mistake made on one host survives on the others. Versions go to
  `.stversions` in the folder root.
- `xattrs=off` (the default): extended attributes are neither sent nor
  applied. Where each host writes its own values into the same files
  (indexers, `com.apple.provenance`), syncing them would ping-pong.
  `check` reports it as drift when it is switched on.
- `perms=ignore` (the default): permission bits are not synced -- each
  host's own policy sets them. Ownership is never synced.
- Conflicts: Syncthing renames the OLDER copy
  `<name>.sync-conflict-<date>-<time>-<device>.<ext>`, which then syncs
  like any file; `check` counts them (`-V` names them).
- Symlinks are synced as links, never followed.
- The folder ROOT must be writable by the syncing user: the marker,
  `.stignore`, `.stversions` and the temporary files are written there.
- Never put an application's live database inside a synced folder.
- **Small files that must arrive soon get a folder of their own**, beside
  the big one:

      FOLDER_data="/srv/data hosts=server,laptop"
      FOLDER_state="/srv/state hosts=server,laptop"

  Syncthing handles each folder in a loop of its own, so a file in `state`
  waits neither for a scan nor for a pull of `data`; the two still share the
  connection. Put it beside, not inside: my-syncthing does not take an inner
  folder's files out of the outer one. Run `--install` on every host while
  the new folder is still empty: then it sends and receives everywhere at
  once. A peer whose folder already holds files starts receive-only, and
  files that peer keeps writing would hold it there.

## disable / enable

Syncthing's own per-folder `paused` flag, on this host only: it lasts across
restarts, touches no data, and the other hosts go on among themselves.
`--install` leaves it as it is; the status shows it
(`DISABLED here since ... [paused=true]`); it is never an alert. Without a
folder name, both act on every folder of the host.

## status and check

Per folder: state, completion per device, bytes needed, errors, conflict
files. A device that still needs something says what beside its percentage,
which is never 100% then (`peer: 99% [valid; needs 8 item(s), 6.4 MB] -- syncing`,
or `unchanged since 2026-12-19 10:12] -- stalled`: Syncthing's completion counts
bytes, so 6.4 MB of 40.6 GB rounds to 100). Per host: the hub connection -- on
the hub, every device's -- (`connected via <address> since <time>`, or
`NOT connected, last seen <time>`, `never seen` for a device Syncthing never
met), the Syncthing version, and the settings `--install` would change.
`diag devices` prints Syncthing's own record of when it last saw each device,
as JSON: what a script asks to know whether a device connected since some
moment, where `connected` only says how it is right now.

Conditions (`CONDITIONS` picks): `not-running` (Syncthing refused or missing:
at once), `not-answering` (it runs but stays silent for 20s -- starved or busy
with a scan, say: only when the next check finds it so too), `hub-unreachable` (after
`HUB_GRACE`), `folder-error` (with Syncthing's own error text), `disk-low`,
`conflicts`, `out-of-sync` (after `SYNC_GRACE`), `stall` (a device connected,
while this host has it all, yet making no progress -- its index sequence does
not move and its need does not shrink -- for 10 minutes, tracked across `check`
runs in `state.json`; doctor's "not taking them"; the folder then reads
`complete here, stalled on <device>`, or `complete here, syncing to <device>`
while it is taking them, not `in sync`), `drift` (a setting not as configured).

`hub-unreachable` is not told while this machine is offline: it has no route
out, or it is a Mac in a dark wake (`pmset -g systemstate` lists no
`Graphics`). A Mac asleep on battery still runs `check` in its dark wakes,
with no network or with a route but no name lookup, and the hub's state is
then unknown, not bad. `status` adds `-- this Mac is offline [<why>]` to the
hub line. A socket a sandbox or firewall refuses is no missing route: the hub
is judged as usual.

`out-of-sync`, and a `folder-error` from failed pulls, are not told on a peer
while its hub is not connected: Syncthing keeps both until a pull succeeds, and
without the hub none can. `hub-unreachable` tells the cause; `status` still
shows what each folder needs and its errors. A folder in state `error` (its
disk full, its path gone) is told with or without the hub.

A condition that cannot be judged this way is forgotten without a `cleared`:
once it can be again, it is told anew if it holds, its grace started afresh.

`disk-low` tells that a disk is filling up while Syncthing still syncs. Below
a floor of free space Syncthing stops: every folder, when the volume of its
database (its config directory) is below `minHomeDiskFree`; one folder, when
that folder's volume is below its `minDiskFree`. The condition holds while
free space is below `DISK_LOW_FACTOR` times that floor (2: a 2 % floor is
told below 4 %), with the raw values: `the database (<path>): 2.40 % free
[24.0 GB of 1.0 TB] -- near Syncthing's floor 2 %, ...`, `BELOW` once the
floor is passed. A floor of 0 is no floor, and is not told.

`check` runs
`ALERT_NOW <subject> <body>` when a condition first holds, `ALERT_LATER`
once if it still holds `ALERT_DELAY` later, and `ALERT_NOW` once more when
it clears. A condition `ALERT_REPEAT` names (`<condition>... <interval>`,
default `disk-low 6h`; empty: none) gets `ALERT_LATER` again each interval
after the last one while it holds, its body saying so -- a full disk mails
four times a day until it is freed. `--test-mail` sends one test through
`ALERT_LATER`.

## doctor, rescan, restart

`doctor [<FOLDER>]` explains, read-only, why a folder is out of sync here:
1 the connection to each of its devices, 2 the state, 3 the files still
needed here (what "out of sync" refers to) and 3b what the others still
need from here -- how many and how much; a device that is connected, while
this host has it all, yet making no progress for 10 minutes is said to be
not taking them (with when it stopped moving): look on that device --, 4 the
per-file errors -- usually THE reason --, 5 conflict files, 6 the ignores (a
file ignored here never arrives, by design), 7 disk space and Syncthing's
reserve, 8 the clock.

The remedies, least invasive first:

1. `rescan [<FOLDER>]` (a stale index settles), then `restart`.
2. One file stuck: delete it HERE; the others send it again.
3. A conflict file: merge by hand (a KeePass database: Database > Merge From
   Database), then delete the conflict file.
4. A permission error: fix the owner or mode of the path named, then 1.
5. Last resort, on a host whose copy is NOT the only good one: remove the
   folder in the web UI; `--install` adds it again on the same path -- the
   data stays, the index is rebuilt.

`rescan <PATH>` scans one absolute path -- a file or a directory -- in the
deepest folder holding it (Syncthing's `POST /rest/db/scan?folder=<id>&sub=<path
below its root>`); a path in no folder is an error. A writer whose change must
reach the others now runs it after the write, so the change no longer waits
for Syncthing's file watcher: on a Mac that is fseventsd, which, once behind,
delivered a hub file's events up to 27 minutes late. Because `POST /rest/db/scan`
blocks in Syncthing until the folder finishes its active work and the requested
scan, a call that has not returned within 20s checks `GET /rest/db/status`: if
the folder is actively busy (`scanning`, `syncing`, ...), `rescan` succeeds and
reports its state (Syncthing runs the queued scan once the current one finishes);
if Syncthing does not answer or the folder is idle/error, it fails as usual.

## The web UI's certificate

With the web UI over https, Syncthing's own certificate makes the browser
warn at `https://127.0.0.1`: it is named for the host only, and self-signed.
So `--install` replaces it with one for `127.0.0.1`, `localhost` and the
host's name, valid 825 days (the longest a Mac accepts), and on macOS trusts
it for TLS in the login keychain -- macOS asks for the password in a dialog,
so this needs the Mac's own screen, not ssh. Within 30 days of its end,
`status` and `check` report it as drift and `--install` renews it.

my-syncthing itself trusts the web UI by its certificate being EXACTLY the
one in Syncthing's `https-cert.pem`, compared byte for byte, never as the
anchor of a chain check: Apple's python (LibreSSL) refuses Syncthing's own
certificate that way, so the first `--install` could not even reach
Syncthing to replace it.

To trust a host's certificate on ANOTHER machine (its web UI opened by
name), `--export-cert` copies it to `~/Desktop/syncthing-<host>.cer` with
its subject, expiry and SHA-256 fingerprint, and on macOS prints the
`security add-trusted-cert` line.

## Tests

`my-syncthing --run-tests [<FILTER>]` runs the built-in suite against a stub
Syncthing REST API on loopback -- nothing real is touched. `<FILTER>` picks
tests by title. Each test builds what it needs in a directory of its own, so
the tests run in parallel blocks (one per core); the TAP lines keep each
test's number from the list, and a block's detail prints in one piece.

Where my-syncthing is developed, a commit runs the tests its change needs,
chosen by the commit gate of my-rollout, a deployment tool not published
here: it reads the run list from `--run-tests --list`, runs its choice
by `--run-tests --titles <FILE>`, and on Python 3.12 or newer records the
functions each selected test and its subprocesses ran. The gate also reads
`my-syncthing.tests.links` for explicit links from definitions to tests.

## Learned

### 2026-12-29 20:00  #FROM:two test instances of Syncthing v2.2.0

- A file that changes while its folder pulls waits until that pull has
  ended, whatever the folder's `order`: `smallestFirst` sorts only what the
  running pull already holds.
- A `sub=` scan waits for a running scan of the same folder (1.67 s, to that
  scan's end), not for another folder's (0.00 s).
- Folders share the connection: a small folder's file waits behind the
  blocks already asked for by a big one. `pullerMaxPendingKiB=4096` on the
  big folder about halved that wait.
- Ignoring a subfolder on one side deletes nothing on either side.
- A folder started receive-only never sends the files its own host goes on
  changing: they stay local changes.

### 2026-12-21 20:22  #FROM:POST /rest/db/scan, GET /rest/db/status and GET /rest/events (Syncthing v2.2.0)

- `POST /rest/db/scan` is synchronous on the folder loop: it blocks until the
  folder finishes any active scan or sync and then finishes the requested scan
  (measured 30.95s / 34.71s on a 40.6 GB, 107k-file folder; a concurrent
  single-file `sub=` scan sent 2s in blocked 28.90s).
- During the scan, `GET /rest/db/status?folder=<id>`, `GET /rest/config/folders`
  and `GET /rest/system/status` still answer immediately (`0.00s`), with `state`
  `scanning` (the other active folder states: `scan-waiting`, `syncing`,
  `sync-waiting`, `sync-preparing`, `cleaning`, `clean-waiting`).
- When the HTTP client times out and closes its connection before the active
  scan finishes (tested at 2s on an untouched file), Syncthing still runs the
  queued `sub=` scan immediately once the active scan returns to `idle` (0.8 ms
  later in `/rest/events`).

### 2026-12-08 19:20  #FROM:my-rollout's recorder, as its source says (not published)

The gate's recorder puts a `python3` of its own first on the suite's PATH; a
test is a call of the function `--run-tests --list` names. A child process
counts toward the test running only when started as `python3 <script>` (its
`#!` line or `sys.executable`; not `-c` or `-m`) with PATH and the
`MY_ROLLOUT_REACH*` variables kept. Only the test harness (T.proc) does so.

### 2026-11-30 02:05  #FROM:a hub's syncthing.log, config.xml and GET /rest/db/status (Syncthing v2.1.7)

- With the database's volume below `options.minHomeDiskFree` (2 % there),
  Syncthing puts EVERY folder in state `error`, and `/rest/db/status` carries
  the reason in `error`: `insufficient space on disk for database
  (<home>/index-v2): current 1.60 % < required 2 %`. The folders came back by
  themselves once the space was there again.
- A folder's own floor is its `minDiskFree`; both are `{value, unit}`, the
  unit `%` or empty. The default for a new folder was 1 %.
- Not read anywhere, my assumption: a unit `kB`, `MB`, `GB` or `TB` counts in
  powers of 1000, and Syncthing's percentage is free over total bytes as
  `statvfs` gives them to a non-root user -- what my-syncthing compares with.

### 2026-11-29 23:05  #FROM:GET /rest/stats/device (Syncthing v2.1.7)

- One entry per configured device, this host's own included, keyed by device
  ID: `lastSeen` (RFC 3339, in the host's time zone) and
  `lastConnectionDurationS`.
- A device never seen has `lastSeen` `1970-01-01T01:00:00+01:00`, the epoch,
  not an absent key (seen on this host's own entry).
- A device connected right now showed a `lastSeen` of that very minute. A
  guess from this one reading: it moves while connected.
