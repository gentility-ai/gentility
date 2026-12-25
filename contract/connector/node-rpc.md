# The node control socket: `/node/rpc`

Spec: `docs/superpowers/specs/2026-11-10-connector-as-the-one-agent-design.md`.

One JSON-RPC 2.0 WebSocket from `gentility serve` to the mothership. The
connector holds it for as long as it runs and reconnects with capped, jittered
backoff. It is the node's presence.

The server side is `GentilityWeb.NodeRpc` (the upgrade) and
`GentilityWeb.NodeRpc.Connection` (the socket).

## Upgrade

`GET /node/rpc`, on the web host or the MCP host (the one a connector signed
in at), with one of two `Authorization` headers:

| header | who | checked against |
|---|---|---|
| `Machine <machine_id> <access_key>` | a server | the machine's own access key |
| `Node <node_id> <credential>` | a personal node, or a server enrolled before machines held their own credential | the overlay node's credential |

The caller names itself, and the secret must be that caller's. A node's
credential is never a lookup key. A machine's key finds its machine, which
must be the one the header names; a key from a closed organization answers
`organization_closed` whichever machine is named.
A server needs no place on the overlay to sign in. 403
`{"reason":"unauthorized"}` otherwise, which is also what a deleted machine
and a machine made for a loop's computer get; 403
`{"reason":"organization_closed"}` while the caller's organization is closed;
426 when the request is not a WebSocket upgrade. The secret is checked first,
so a request that is not an upgrade and has a bad secret gets 403, not 426.

A node whose credential is revoked, and a machine whose key is rotated or
which is deleted, is refused (403) at its next connect, and a socket it holds
open is closed `4401` as soon as the change commits. A machine deleted between
the upgrade and its hello is closed `4401` at the hello.

Text frames only; a frame is at most 64,000,000 bytes. A larger frame closes
the socket (1009).

The server sends nothing to an idle node. An idle socket is closed (1002)
after 60 seconds without a frame from the node. A WebSocket ping inside that
window keeps it open. A node that does not ping reconnects every minute, and
its machine's presence flips offline and online each time.

## From the node

One request, first:

| method | params | result |
|---|---|---|
| `rpc.hello` | `{version, overlay_address?, services: [string], runner?}` | `{principal, update: {latest_version, min_version, manifest_url}}` |

`principal` is `{kind: "machine", machine_id}` for a caller that signed in as
its machine and `{kind: "node", node_id, machine_id}` for one that signed in
as a node, where `machine_id` is `null` for a personal node. Only a caller
with a machine is sent a server method. Each `update` field may
be `null`: no release found, or no floor set.

`runner` is `{account, os}` on a machine whose administrator lets agent
sessions run there, and `null` or absent on any other (see "Sessions").
`account` is the one they run as, and `os` is Go's word for the system
(`darwin`).

A refusal is a JSON-RPC error whose `error.data.reason` is its word and whose
`error.message` is prose for a person. Match on `data.reason` and the code,
never on the message. Below the floor: `-32001`, `data.reason`
`upgrade_required` with `data.manifest_url` (the message reads "Connector X is
below the floor Y; update from the manifest."), then close `4426`. A second
hello: refused `-32001 hello_said`. Any other method: `-32001 hello_required`
before the hello, `-32601 unknown_event` after. (`-32001 hello_said` means
code `-32001`, `data.reason` `hello_said`.) Notifications are ignored.

The second request a connector makes, after its hello, for each job that has
ended (see "Jobs"):

| method | params | result |
|---|---|---|
| `job.ended` | `{id, reason, exit, duration_ms, truncated, tail}` | see below |

`tail` is the last 16 KB of output as text, so the ending can be read with
the machine offline. The mothership answers one of three ways, and the
connector does exactly one thing for each:

- `{}`: recorded, or already recorded. Stop sending.
- An error whose `data.reason` is `unknown_job` or `malformed_payload`: it
  will never be recorded. Stop sending, and log it. `unknown_job` is also
  the answer to another machine's job.
- **Anything else**, including `-32601` from a mothership rolled back to
  before jobs, a timeout, and a closed socket: not heard. Send again, with
  backoff, on the live socket and after every hello.

Responses to the server's requests carry the server's id (`"s:<n>"`).

### The floor

`update.latest_version` is the Connector build this deploy ships.
`update.min_version` is the setting `connector_min_version`, published only
when it and the shipped version both parse and the floor is not above the
shipped version; any other floor is published as `null`. Versions are compared
as semver. A version that does not parse, or is missing, is unknown: it is
never below the floor and never refused. A `version` that is not a string is
treated as missing. A `latest_version` that does not parse (today's stamp is
`server-<sha>`) is not an update target on the node's side either: the node
compares it to nothing and updates to nothing.

### The manifest

`update.manifest_url` is `GET /downloads/connector/manifest`, beside the
binary download and, like it, public and unauthenticated:

```json
{"version": "0.1.40", "min_version": "0.1.30",
 "platforms": {"linux/amd64": {"url": "…/downloads/connector/linux/amd64", "sha256": "<hex>"}}}
```

`version` is the config document's `update.latest_version`; `min_version` is
the published floor, or `null`. `platforms` names each binary this deploy
ships by `<os>/<arch>`. A deployment that ships no binary answers 404
`{"reason":"no_release"}`. The config document's `update` block carries the
same digests as `"checksums": {"<os>/<arch>": "<sha256 hex>"}` (lower hex).
The manifest is for discovery: a node verifies a download against the copy in
its authenticated config document, never against the manifest's.

`gentility update` is the exception, because a person runs it and a server may
hold no config document. It reads the manifest at the origin the machine's
credential came from (the MCP host answers it as the web host does), downloads
`/downloads/connector/<os>/<arch>` from that same origin, and checks the
manifest's digest. It ignores `url` and follows no redirect. It installs
whatever is published when its own bytes differ, and compares no versions.

### Presence

A machine-owned node (the hello's principal has a `machine_id`) registers in
the presence registry under `{:node, machine_id}` at hello, with meta
`version` (the binary, or `nil`) and `capver: 5`. The machine reads as
online, `via: "node"`, until the socket closes. Its `last_seen_at` is touched
at hello and on each WebSocket ping (written at most once every three
minutes), which is what keeps it in `list_machines`. A personal node holds the
socket for its own presence and updates, registers nothing, and is sent
nothing. A node whose machine has been deleted is served as a personal node:
its principal's `machine_id` is `null`.

## From the server

Answered only by a machine-owned node. A personal node refuses each with
`-32001 forbidden`; the server never sends one.

| method | params | result |
|---|---|---|
| `node.ping` | `{}` | `{version, uptime_s, engines: ["postgres" \| "mysql"]}` — `engines` required |
| `node.exec` | `{command, timeout_ms, cwd?}` | `{exit, stdout, stderr, truncated}` — `sh -c`, output capped |
| `node.job.start` | `{id, command, timeout_ms, cwd?}` | `{state, ...ending}`; the same answer for an id it already holds |
| `node.session.start` | `{id, command, timeout_ms, stdin, env}` | as `node.job.start` |
| `node.job.read` | `{id, offset, max_bytes}` | `{records, next_offset, state, ...ending}` |
| `node.job.stop` | `{id}` | `{state, ...ending}`; SIGTERM to the group, SIGKILL after ten seconds |
| `node.sql` | `{engine, host, port, database, user, password, sql, read_only, timeout_ms, max_rows?}` | `{columns, rows, row_count, truncated}` — one transaction, read-only when asked |

The server sends `timeout_ms` on `node.exec` and `node.sql` only. It sends
neither `cwd` nor `max_rows` today. `port` and `user` may be `null` (the
driver's default). The node must apply its own row and output caps so that
every answer fits in one frame: the server refuses a frame over 64,000,000
bytes by closing the socket, the call then answers `closed`, and an exec or
write op is not retried (see the fallback rule below).

`node.sql`'s `columns` is the column names in order, and `rows` is an array of
arrays aligned with `columns`; each value is a JSON scalar or a string, as the
driver renders it. A result with rows and no `columns` is refused. A result
with `truncated: true` is failed in band by the server ("the node truncated
the result (N rows); raise its cap or narrow the query"), never passed on as
a partial answer.

A query that fails is a JSON-RPC error whose `message` is the database's.

`engines` is the database engines this build can speak: always both,
`postgres` and `mysql`, for the Go drivers. It gates agent-mode Sources on the
machine: the server records each engine as the machine's database client
(`psql`, `mysql`) when the capability probe runs, which it does half a second
after every machine-owned node's hello. A `node.ping` answer without an
`engines` list is an error the server logs; it keeps the capabilities it had.

### Jobs

Spec: `docs/superpowers/specs/2026-12-20-machine-jobs-and-the-looper-tool-design.md`.

A job is a command the server runs apart from the socket, under an id the
mothership minted before it asked. `timeout_ms` is required and at most 24
hours.

`state` is `running` or `ended`. An ending is `{reason, exit, duration_ms,
truncated}`:

| `reason` | means | `exit` |
|---|---|---|
| `exited` | the shell exited | its code |
| `timed_out` | killed at `timeout_ms` | `null` |
| `stopped` | killed by `node.job.stop` | `null` |
| `lost` | the daemon restarted under it | `null` |
| `not_started` | the command could not be run (a `cwd` that is not there) | `null` |

A refusal is a JSON-RPC error whose `data.reason` is one of `busy` (four jobs
already run), `unknown_job` (on `read` and `stop`, for an id this connector
does not hold) or `malformed_payload`. A refused start made no job.

`records` is the job's output as the connector read it: an array of
`{t, s, d}`, where `t` is milliseconds since the job started, `s` is `"out"`
or `"err"`, and `d` is the text. A record is one line where the command wrote
whole lines and is cut at 64 KB where it did not; a `d` that does not end in
a newline is the first part of a line the next record of that stream
continues. `offset` and `next_offset` are byte positions in the connector's
file and always fall between records. A page holds at least one record,
whatever `max_bytes` says, and an empty `records` with `state: "ended"` is
the end.

A connector that predates jobs answers `-32601`, and the mothership says so
in words: "this machine's connector is too old to run jobs". No capability is
advertised and nothing is negotiated.

### Sessions

Spec: `docs/superpowers/specs/2026-12-22-runners-design.md`.

A session is a job that runs a coding agent. `node.session.start` begins one,
and from then on it is a job: `node.job.read`, `node.job.stop` and `job.ended`
serve it unchanged, and it counts among the four that may run. It differs in
where and as whom it runs:

- **As the account in the machine's own `runner.json`**, through that account's
  login shell. The mothership never names an account. When the connector cannot
  become it, nothing runs and the job ends `not_started`.
- **In a fresh folder** that belongs to the account. It takes no `cwd`.
- **With `env`**, a map of names in capitals to values, added to an environment
  written out in full, and **`stdin`**, a string. Both are kept in memory only:
  they are in no file or log. `command` is kept as any job's is, so a secret
  goes in `env` and is named by its variable.

When it ends, however it ends, the connector kills everything running as the
account and closes the folder. It does the same at its next start for a
session the last daemon left. It stops a session by itself when the mothership
says the organization is closed (`4403`, or a dial answered
`organization_closed`).

It adds one refusal word, `not_a_runner`. `busy` also means that a session
already runs, since one does at a time, or that something an earlier one left
still runs as the account and will not end. It is a method of its own because a connector
ignores a field it does not know: one that predates sessions would run an agent
as itself, which on a Mac is root. It answers `-32601` instead.

### Timeouts

The server's timer is the caller's timeout, for every method, whether or not
the params carry `timeout_ms` (`node.ping` does not).
When it fires the call is over: a caller still waiting is answered `timeout`,
and an answer that arrives later is dropped silently. `node.exec`'s
`timeout_ms` is a second shorter than the caller's (at least a second), so the
node's own timed-out answer, with its exit code and partial output, arrives
first.

Cancellation on timeout: the node slice defines whether a timed-out
`node.exec` is killed (process group) or allowed to finish with its result
dropped. Until then the server treats a timeout as "effects unknown" and never
retries it.

## Codes and closes

Errors: `-32700` not JSON and `-32600` not JSON-RPC or a binary frame, both
with `data.reason` `malformed_payload`; `-32601 unknown_event`; `-32001` any
other refusal word. This door never sends `-32602`.

Closes:

| code | why |
|---|---|
| `1002` | idle: no frame from the node in 60 seconds |
| `1009` | a frame over 64,000,000 bytes |
| `1012` | deploy drain (reconnect) |
| `4401` | `credential_revoked`: the node was revoked, at once |
| `4426` | `upgrade_required`: the hello was below the floor |

## Bridge

Until the Crystal agent is deleted, `Gentility.Connector.NodeBridge` maps
Crystal's `ping`, `check_capabilities`, `execute`, `psql_query` and
`mysql_query` onto these methods and back, so every
`Gentility.Connector.call/4` caller is served unchanged. Any other Crystal op
is `unsupported`.

### Fallback during cutover

`Gentility.Connector.call/4` asks a live node socket first. It falls back to
the Crystal agent, when one is connected, as follows:

| node outcome | Crystal agent connected | no Crystal agent |
|---|---|---|
| `unsupported` (a Crystal-only op, or the node answered `-32601` method not found) | the op runs there | `{:error, "The Connector does not support <op>"}` |
| `timeout`, or the socket closed mid-call | the op runs there only if it is safe to repeat | `{:error, :timeout}`, or `{:error, :not_connected}` when the socket closed |

Any answer the node does give, success or error, is final.

Safe to repeat means `ping`, `check_capabilities`, or a query sent with
`read_only: true`. For every other op the node's error is returned and the
server logs that it was not retried because the node may have run it. This is a
rule, not a hint: an `exec` or a gateway install is never run twice to cover a
silent node. A repeatable op that times out on the node and then runs on the
Crystal agent can take up to twice the caller's timeout.

## Jobs on the mothership

What `Gentility.MachineJobs` does with the `node.job.*` methods and
`job.ended`.

- **Refusals are read by `data.reason`**, never by the code. An error that
  names none of the refusal words is a fault, and says nothing about whether
  a start was heard.
- **A start** is asked after its fact is committed. Refused, the job ends at
  once. Unanswered, or answered by a fault or a closed socket, it is asked
  again with the same id for thirty seconds and never after that: a connector
  that had lost its disk would run the command twice. An answer of
  `not_started` is recorded, since no report need follow it. Any other ending
  in an answer is left to `job.ended`, which brings the tail.
- **`job.ended`** is taken from a machine's connection only; a personal node
  is answered `unknown_event`. `tail` is cut to its last 16 KB whatever was
  sent, and an `exit` that is not an integer or `null` is
  `malformed_payload`. A `reason` the mothership does not know is kept as an
  ending of unknown reason. A failure to record is the error `not_recorded`,
  to be sent again, and the socket stays up.
- **A check** asks `node.job.read` once the thirty seconds are over and again
  five minutes past the job's deadline. `unknown_job` ends the job as lost,
  and an ending is recorded. A machine that cannot be reached is asked again
  hourly, until a day past the deadline.
- **A Crystal agent is never asked.** A machine served only by one is refused
  `no_connector`: whatever Connector it has holds no credential for the
  machine, so it has no socket here.
