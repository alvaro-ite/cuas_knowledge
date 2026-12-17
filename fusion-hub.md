# Our SAPIENT fusion hub (`sapient_hub` repo)

Our own fusion-node server: sensors (Scout, ADS-B node, simulators) connect to it as TCP clients; it acknowledges,
tracks and tasks them. No Scout/ADS-B fusion [decision 2026-12-09, user]: the Scout reports drones (Remote ID), the ADS-B
node manned aircraft, so they never see the same object; fusion waits for a second sensor of the same kind. Behaviour contract: `sapient.md` → "Contract: our SAPIENT server".
Repo `repositories/sapient_hub` (sibling of this repo; GitHub `alvaro-ite/Sapient-Hub`), Python asyncio, **written by the user with Claude coaching**
(rules and lesson progress in that repo's `CLAUDE.md` and `LESSONS.md`). Started 2026-12-01.

## Identity
- Hub node_id (sent as `node_id` in its RegistrationAck and later tasks): `07760ef5-92c6-4d90-8f10-596492f715fc`
  [decision 2026-12-02, fixed in `src/definitions.py`]. A Registration that fails validation is rejected
  (RegistrationAck `acceptance = false`, `ack_response_reason` = the problems, plus a SAPIENT Error) and gets no session
  [decision 2026-12-09]; the ASM simulator ignores `acceptance`.
- Session rule [decision 2026-12-02]: a sensor must send a Registration **on every new TCP connection**; reports whose
  node_id did not register on that same connection are ignored and answered with a SAPIENT Error. A new Registration with the
  same node_id replaces the previous session (last one wins) and the hub closes the old connection [decision 2026-12-09].
  A connection without an accepted Registration 30 s after connecting (`REGISTRATION_TIMEOUT`) is closed [decision 2026-12-09].
- Log [decision 2026-12-09; per-sensor folders 2026-12-10]: `logs/<node_id>/sapient-YYYY-MM-DD.jsonl` (UTC day) in the hub
  repo — incoming lines in the sender's folder, outgoing in the destination's; a node_id that is not a valid UUID goes to
  `logs/unknown/` (never untrusted text in a path). One compact JSON line per message,
  fields aligned with the Scout-gateway and ADS-B logs. Received: `received_at` (UTC ms, `Z`), `ingress: "sapient"`,
  `kind` (SAPIENT content type), `source` (sender node_id), `remote` (`ip:port`), `length`, `payload` (proto field
  names), `problems` (validation). Sent: `sent_at` (time of the attempt), `egress: "sapient"`, `kind`, `destination`,
  `remote`, `length`, `payload`, `sent` (false if the write failed) [verified: sapient_hub src/hub.py, 2026-12-09].
  The ADS-B node writes the same line format since 2026-12-17 (sensors/adsb.md), so its log and the hub's compare line by line.
- Liveness rule [decision 2026-12-02]: a node is marked stale when no StatusReport has arrived for more than 2 × the
  `status_interval` declared in its Registration (`STALE_FACTOR`), measured with the hub's own receive clock; a new
  StatusReport makes it active again. Stale nodes are only marked, not disconnected. Scout (declares 60 s, sends every
  10 s) therefore goes stale only after 120 s of silence.
- Validation rule [decision 2026-12-02]: every decoded message is checked against the proto options (`is_mandatory`,
  `is_uuid`, `is_ulid` on fields, `is_mandatory` on oneofs, recursively); problems are logged and returned in one SAPIENT Error (`packet` = received bytes,
  `destination_id` = sender's node_id) and the message is still processed. Undecodable bytes: Error + skip, connection
  kept. Coverage on the harness validator test vectors: 38/38 valid pass, 183/193 invalid caught; the 10 left break
  hand-written harness C# rules (ICD version text, manufacturer/model, dependant_nodes, follow_object_id, …) [verified: sapient_hub src/check_testdata.py, 2026-12-02].
- Track rule [decision 2026-12-02]: one track per `(node_id, object_id)`, latest detection wins; a track is dropped
  10 s (60 s since 2026-12-10) after its last update (`TRACK_TIMEOUT`). Only StatusReports count as heartbeats, detections do not.
  The hub trusts the sensor's grouping: same `object_id` = same object. ADS-B object_ids are derived from the ICAO
  address (`sensors/adsb.md`), so an ADS-B track is effectively per aircraft; the 10 s timeout still drops and re-creates
  it during reception gaps (12 of 39 aircraft on 2026-12-10, gaps 13–31 s plus longer ones around reconnects)
  [verified: sapient_hub logs 2026-12-10] → `TRACK_TIMEOUT` raised to **60 s** for all sensors [decision 2026-12-10].

## Port
- On the test PC: **14200** [decision 2026-12-01], clear of the harness (14000–14007, 12002–12003) and the taps (14100/14101),
  so harness and hub can run side by side. LAN sensors need an inbound firewall allow: the process that listens is the
  **base** interpreter (`...\Python313\python.exe`), not `.venv\Scripts\python.exe` (a launcher that starts it)
  [verified: Get-NetTCPConnection owner of :14200, 2026-12-10], so a per-program rule must name the base python.exe;
  the hub uses a port rule "sapient_hub TCP 14200" (Domain, Private) instead. Local rules are active on the test PC.
- The `system-overview.md` proposal of 14001 (Scout only changes IP) applies to a hub deployed where no harness runs.

## What to take from the Dstl harness (paths relative to the harness repo) [verified: harness code, 2026-12-01]
| need | where |
|---|---|
| message definitions | `SapientServices/sapient_msg/bsi_flex_335_v2_0/*.proto` + `sapient_msg/proto_options.proto` (copy with folder layout; Apache-2.0) |
| machine-readable field rules | `proto_options.proto` options on fields: `is_mandatory`, `is_uuid`, `is_ulid`, `is_time` |
| framing | `SapientServices/SocketCommsCommon.cs`: 4-byte little-endian int32 length + protobuf |
| validation rules | `SapientServices/Data/Validation/*.cs` (Main, Registration, DetectionReport, StatusReport, Task, TaskAck; taxonomy in `CommonValidator.cs`) |
| validator test vectors | `SapientServicesValidator.UnitTests/True/` (38 valid) and `False/` (193 invalid, named after the broken rule) |
| what a fusion node does on each message | `SapientDmmSimulator/.../TaskForm.cs` `DataCallback`, `GenerateRegistrationAck` (own node_id, destination_id = sensor node_id, fresh timestamp; it always accepts) |
| task encodings | `SapientDmmSimulator/.../Default.Task.*.json`, `Default.RegistrationAck.json` |
| session rules | `SapientDataAgent/.../Common/SapientDataAgentClientProtocol.cs` (reports only after Registration; ULID report_id) |
| routing tasks/errors to a sensor | `Common/DmmDataAgentTaskingProtocol.cs` (by `destination_id`); who may task: `TaskPermissions.cs` |
| Error reply pattern | `SapientServices/ClientBase.cs` `PublishErrorMessage` |

## What not to copy
- The receive loop (`SapientServerClientHandler.cs`, `SapientClient.cs`) + `ByteDataMessageBuilder.cs`: burst bug, see
  `test-harness.md`. Read exactly 4 bytes, then exactly N; cap N; close the connection on a bad length.
- `NotEmpty` checks that reject a legitimate numeric 0.
- Database layer, WinForms GUIs, the one-sensor-per-agent split, the dependency on the Windows locale.

## Sensor behaviour the hub must tolerate [verified: tap captures, see sensors/*.md]
- Scout: after a server-side drop (e.g. hub restart) it reconnects but stays silent, so it is closed by the registration
  timeout again and again; only re-saving its SAPIENT settings makes it register (2026-12-15, sensors/scout.md).
- Scout: status every 10 s while declaring 60 s; always INFO_NEW; SYSTEM_GOODBYE + reconnect on every settings save;
  clock ~1.9 s ahead of the test PC (see the PC clock note below); detections only while the target moves.
- Test PC clock: was not synchronised (w32tm source "Local CMOS Clock"), 1.04 s slow vs time.windows.com on 2026-12-10;
  the NTP-synced ADS-B Pi's timestamps arrived ~1.0 s "in the future" [verified: w32tm /stripchart, hub log]. Hub
  timestamps (`received_at`, RegistrationAck/Task timestamps) carried this error. Synced the same day (w32time peer
  time.windows.com); still drifts ~0.16 s within 2 h between polls [verified: w32tm 2026-12-10].
- ADS-B node: sent its 14-min backlog at once after a network stall (2026-11-30); the Pi now drops the connection on a
  stall and re-registers instead (`decisions.md`), but any sensor may still deliver several messages in one TCP read.

## Test partners on the test PC
- ASM simulator (deployed harness `ASM1\SapientAsmSimulator.exe <port> <node_id>`): connects to 127.0.0.1 (its config
  `SapientDataAgentAddress`); pass a UUID as node_id because its default `FixedASMId` is a ULID [verified: app.config, Program.cs].
  Answers every task with a `Default.TaskAck.*.json`, including NotSupported/Unknown.
  A Task with `command.request = "Status"` (plus task_id ULID and `control = CONTROL_START`, nothing else) makes it send a
  StatusReport and a TaskAck with our task_id, TASK_STATUS_ACCEPTED, reason "Request status task was accepted." within
  ~0.2 s, in either order; an unknown request string gets TASK_STATUS_REJECTED "Unknown task request type."
  [verified: run against sapient_hub 2026-12-02; TaskMessage.cs, TaskAckGenerator.cs, Default.TaskAck.Request.*.json].
  It is a WinForms window: connects on start, but sends Registration / StatusReport / DetectionReport only when their
  buttons (or "Loop" checkboxes) are clicked; its log says "Send ... Succeeded" even if the server already closed the
  socket (the error only shows on the next send) [verified: ClientForm.cs, run against sapient_hub 2026-12-01].
  Its locations (status node_location, detections) declare `LOCATION_COORDINATE_SYSTEM_UTM_M` + zone 30U but carry
  x=51.1739726374, y=-1.82237671048 (lat/lon-like values); status_interval 5 s is declared in its Registration
  [verified: decoded by sapient_hub 2026-12-02, ASM1/Default.*.json].
  Its detections all carry the same fixed location from `Default.DetectionReport.json`, and in the deployed ASM1 config
  (`SapientASMsimulator.dll.config` `IndividualDetectionIDs = True`) **every detection gets a new object_id**, so a track
  table sees one new track per detection. With `False`, each Send Detection click (or each Loop run) keeps one object_id
  for its detections; there is no UI toggle [verified: DetectionGenerator.cs `GenerateDetections`, AsmMainProcess.cs:217].
  Its **Send File** button sends any SAPIENT JSON file, but with `ValidationEnabled = True` (same config, default) it
  refuses to send an invalid one ("Message was not sent." + reasons); set `False` to push invalid test vectors to a
  server, then back to `True` [verified: run 2026-12-09, SapientServices/ClientBase.cs `Validate`].
  That config file is not tracked by the harness git repo. The window's detection-loop interval box is in
  **milliseconds** (default 100 → 10 detections/s, `Thread.Sleep`), unlike the status loop box (seconds)
  [verified: ClientForm.Designer.cs `DetectionTime.Text = "100"`, DetectionGenerator.cs].
- SapientTap in front of the hub as an independent decoder: `--listen 0.0.0.0:14102 --upstream 127.0.0.1:14200` [inferred: not run yet].
- Real Scout and ADS-B node: change their SAPIENT target to the PC's LAN IP and port 14200.
  Scout: **connected** to the hub since 2026-12-10 11:15 UTC (details `sensors/scout.md`); detections not yet seen.
  ADS-B node: **done** — connected to the hub on :14200 since 2026-12-10 09:20 UTC; 6 sessions that day, every
  Registration acked (`acceptance: true`), the hub sent a `request: "Status"` Task right after each ack and the node
  answered TaskAck COMPLETED + a StatusReport; no Error messages [verified: Pi logs/sapient-2026-12-10.jsonl].

## DoS limits (since 2026-12-14) [verified: sapient_hub src/hub.py, src/definitions.py]
What a sensor connecting to the hub must stay within (values in `definitions.py`, may change):
- Message size ≤ 64 KB (length prefix above → connection closed); a body must arrive within 10 s of its length prefix.
- At most 5 messages before the Registration is accepted (more → dropped; 10 → closed); Registration within 30 s.
- Per registered node, per 60 s window (fixed, starts at its first message): 60 + 200 × its current tracks (tracks
  counted up to 50). Over it: messages dropped silently (not logged), one SAPIENT Error "Rate limit exceeded: …"
  per window; over 2 × the limit → connection closed; the count is per node_id, so reconnecting does not reset it.
- At most 10 open connections per source IP and 50 in total (extra ones are closed at once, no reply).
Behind C2LYNX's nginx `stream` (c2lynx-sapient.md) every connection comes from nginx's IP, so the per-IP cap must be raised or switched off there and `remote` in the hub log is nginx, not the sensor [inferred].
Sensors should log any Error they receive. Measured peaks the limits were sized from: Scout 274 messages in 60 s with
one drone, ADS-B 78 (sensors/scout.md, sensors/adsb.md).

## Sensor login (since 2026-12-15) [verified: sapient_hub src/auth.py, src/hub.py, simulator tests 2026-12-15]
What a sensor must do to be accepted by the hub:
- Put the credential in the Registration's **envelope** field `additional_information` (`SapientMessage` field 13, not
  inside `registration`): `cuas_<serial>:<password>`. The hub splits at the **first** `:` (the password may contain
  `:`); both parts must be non-empty and the text must start with `cuas_`. Only the Registration carries it.
- Check: phase 1 (now) = a test-user table inside the hub; later C2LYNX's backend with the same answers
  (`c2lynx-sapient.md`). Answers so far: accepted, or 401 (unknown user or wrong password). No node_id binding yet
  (the backend's 409 comes later), so a credential is not tied to a node_id.
- Rejected: RegistrationAck `acceptance: false`, reason always "Authentication failed", then the hub **closes the
  connection**. Hub console audit line: `Registration Rejected node_id=<id> motivo=<code>`, codes `Missing_Credentials`
  (no `cuas_…:…` text), `401`, `Invalid_Registration` (validation problems: an Error with the problems is sent first and
  the ack lists them; also closed, even on a connection that was already registered).
- Accepted: unchanged (ack `acceptance: true`, then a `request: "Status"` Task).
- Secrets: the hub logs `additional_information` as `"***"` and an Error's `packet` as `"<N bytes>"` in its JSONL and
  never prints the password. Sensors must keep the credential out of git and out of their own logs.
- A sensor that reconnects at once after a rejection loops; reconnect with backoff. Credentials are given to each
  sensor's operator directly, never written in this repo.
- Node_id whitelist (since 2026-12-15, user decision): node_ids in `auth.NO_LOGIN_NODES` are accepted without a
  credential (console `Login OK: <id> as whitelist`). Only entry: the Scout (cannot send a password; TLS client
  certificate later). Risk accepted for the test phase: a node_id is not secret, so anyone sending the Scout's node_id
  gets in without a password and can replace the real Scout (last-wins) [verified: Scout accepted 2026-12-15 15:20 UTC].

