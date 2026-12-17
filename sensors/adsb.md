# ADS-B (Raspberry Pi)

## Existing service
readsb + own MQTT publisher (`main.py`, systemd `c2lynx-adsb`) on the Pi, source_id `pi5-adsb-01`, serial `PI5-ADSB-01`.
Current topics `cuas/devices/PI5-ADSB-01/data` and `/health` [verified: pi-config/config.json 2026-11-26];
the `c2lynx/adsb/v1/...` topics below are from the 2026-11-10 captures and no longer used.

## SAPIENT node (implemented 2026-11-26; enabled and first run against the harness 2026-11-30)
- Runs inside `main.py` (repo folder `sapient/`): every aircraft record and health message published on MQTT is
  also sent over SAPIENT, so content and timing match MQTT [verified: Raspberry_FlightRadar sapient/client.py].
- node_id **`c6992234-fd97-4959-95c3-fd06f68be85a`** (fixed). Target: harness tap TCP :14101 until 2026-12-10, since then
  our hub (test PC :14200, `fusion-hub.md`). Switch: `sapient.enabled`.
- Seen from the hub (2026-12-10): Registration (545 bytes) passes the hub's validator; a "Status" Task is answered with
  a StatusReport and TaskAck **TASK_STATUS_COMPLETED** (no reason) in ~65 ms (the ASM simulator answers ACCEPTED).
  Consecutive detections often repeat the same position (aircraft.json keeps the last fix), so a repeat is not a new
  fix. Message timestamps agree with NTP; the hub PC's clock was the one off [verified: sapient_hub logs, w32tm].
  Before 9b4abe0 the object_ids were time-based ULIDs (e.g. `01M9FM…`); from then on they start with `0000000000`.
- Registration: NODE_TYPE_PASSIVE_RF / "ADS-B", status_interval 30 s (= real health cadence), commands: request
  "Registration" and "Status" only (others → TaskAck REJECTED).
- DetectionReport: `id` = ICAO; `object_id` = ULID **derived from the ICAO address** (time part 0, rest from
  SHA-256(node_id:ICAO)), so the same aircraft always has the same object_id, also after restarts or long gaps (since 2026-12-10); location LAT_LNG_DEG_M + WGS84_E
  (z = altitude_geom_m), ENU velocity omitted when speed is 0, confidence 0.9, class `Air Vehicle`, rest in object_info.
  Records without position are skipped. StatusReport per health message, INFO_UNCHANGED when unchanged, node_location set.
- Not queued while disconnected; after each RegistrationAck: last StatusReport + current aircraft once. GOODBYE on stop.
- Config keys (Pi repo `pi-config/config.json`, applied with `./update`): `sapient.enabled`, `sapient.host`, `sapient.port`
  (hub on the test PC :14200 since 2026-12-10; harness tap :14101 before), `sapient.node_id`, `sapient.ack_timeout_seconds`, `sapient.reconnect_max_seconds`. Message
  contents: `sapient/messages.py`. Log of every message in and out: `logs/sapient/sapient-YYYY-MM-DD.jsonl` on the Pi.
- Logs on the Pi (since 2026-12-17) [verified: Raspberry_FlightRadar main.py, sapient/client.py, Pi logs/ 2026-12-17]:
  one folder per kind, one file per UTC day, kept 7 days (hourly purge): `logs/data/data-*.jsonl`,
  `logs/health/health-*.jsonl` (line format unchanged: `attempted_at`, `topic`, `sent`, `payload`),
  `logs/sapient/sapient-*.jsonl`. Older flat files (`logs/<kind>-*.jsonl`) were moved by hand into the folders; the
  uploader and purge still also look for flat files (none left).
  The SAPIENT log uses **the hub's line format** (fusion-hub.md → Log), so node and hub lines can be compared one by
  one: in `{received_at, ingress:"sapient", kind, source, remote, length, payload, problems:[]}`, out `{sent_at,
  egress:"sapient", kind, destination, remote, length, payload, sent}`; `length` = body without the 4-byte prefix,
  `payload` = MessageToDict with proto field names, `problems` always `[]` (the node does not validate), `remote` null
  on unsent lines while disconnected. Files before 2026-12-17 keep the old format (`attempted_at`, `direction`,
  `sent`, `message`); the old-format part of 2026-12-17 was deleted. Readers changed: `log_uploader.read_lines` (also
  used by the GET `log_api.py`) reads the folders; only tests read the SAPIENT log. Live: node logged the hub's Status
  task with length 132 and its TaskAck with length 122, the same sizes as the hub's lines for such a task;
  a same-task payload comparison against the hub's own lines is still to do. Login password: no hits in the new
  logs or the journal (2026-12-17).
- Stall handling (since 2026-11-30): socket send buffer 16 KB (`sapient.send_buffer_bytes`) and TCP_USER_TIMEOUT 20 s
  (`sapient.stall_timeout_seconds`); a send blocked > 1 s also drops the connection. A stall therefore ends in
  reconnect → Registration → current state once, never in a delayed backlog burst. Re-registration happens only after a
  reconnect (no periodic re-registration, by decision) [verified: client.py + test with a fake node that stops reading].
  Before this fix the kernel send buffer held the 14-min backlog of the first run and released it as one burst.

- **Login (since 2026-12-15)** [verified: Raspberry_FlightRadar sapient/client.py, sapient/test_sapient.py, Pi journal +
  hub console 2026-12-15]: every Registration carries `<username>:<password>` in the envelope's `additional_information`
  (field 13), nothing else carries it. Username = config key `sapient.username` (now `cuas_TEST01`, a user in the hub's
  test table; `cuas_PI5-ADSB-01` expected for C2LYNX [inferred]). Password = env `ADSB_SAPIENT_PASSWORD` in the Pi's
  gitignored `pi-config/credentials.env` (installed to `/etc/c2lynx-adsb/credentials.env`; `./update` keeps the line),
  never in config.json. Missing username or password → startup warning, Registration sent without credential.
  Logs: `additional_information` written as `"***"`, an incoming Error's `packet` as `"<N bytes>"`; never printed.
  Refused ack → error log with the reasons, wait ≤ 5 s for the hub to close, then reconnect after 1, 2, 4, 8, 16 s,
  then every `sapient.reconnect_max_seconds` (30). The backoff drops back to 1 s only after a connection that stayed
  registered ≥ reconnect_max_seconds, so accept-then-drop loops cannot storm either.
  Test 2026-12-15: wrong password → hub `Registration Rejected … motivo=401`, Pi logged "Authentication failed" + closed
  connection, retries at 1/2/4/8/16/30 s; right password → hub `Login OK`, Status task answered COMPLETED in 86 ms,
  StatusReports and DetectionReports flowing; password found in neither `logs/`, the full journal nor tracked files.
- Reconnect storm seen at the hub: 61 Registrations from 192.168.1.87 in one minute (2026-12-10 14:05 UTC, a new connection every ~0.4 s, each accepted) and 16 on 2026-12-14 09:45 UTC [verified: sapient_hub logs]. Cause not known; one candidate is two ADS-B processes with the same node_id, each new Registration making the hub close the other's connection (last-wins), which then reconnects [inferred]. Peak rates on 2026-12-10 (poor-reception site, at most 4 aircraft in a minute): busiest 60 s = 60 reports for one aircraft (the 1 Hz design ceiling) and 78 messages in total.

## What SAPIENT carries compared with MQTT [verified: Pi logs 2026-12-10, sapient/messages.py]
- Same trigger and same source records: each MQTT aircraft message with a position → one DetectionReport, each health
  message → one StatusReport, at the same moment (2026-12-10 window: 347 MQTT aircraft with position → 355 reports;
  122 health → 130 status; the extras are the current-state resend after each (re)registration and Status task answers).
- Aircraft without position (Mode S only) are not sent over SAPIENT (938 of 1,285 aircraft messages that day).
- Rate: at most one report per aircraft per second, only when readsb has something new (aircraft.json polled every 1 s);
  well-received aircraft give ~1 Hz, poor reception leaves gaps of several seconds. No fixed-rate repeat, no `lost` state.
- Content differs: speed/track are sent only as ENU velocity (m/s, omitted when speed is 0); other aircraft fields go
  to object_info as text. StatusReport carries only system OK/WARNING, readsb and decoder state and node_location —
  the MQTT health's system, radio, broker and counters are not sent. Edit `sapient/messages.py` to add more.

## Receiver hardware (Pi) [verified: kernel log + readsb journal 2026-12-10]
- 2026-12-10: the RTL-SDR stick failed to enumerate on USB 1-1 (`device descriptor read/64, error -110`,
  `device not accepting address, error -62`) → readsb loops on `rtlsdr: no supported devices found`; only health
  goes out (decoder down). Power was fine (`throttled=0x0`). Fix: reseat the stick, direct port, no hub/extension.
- The DVB TV driver (`dvb_usb_rtl28xxu`, `rtl2832`, `rtl2832_sdr`) is **not blacklisted** on this Pi and grabbed the
  stick at boot; it must be blacklisted (`/etc/modprobe.d/blacklist-rtl-sdr.conf`) or readsb can fail even with a
  working stick.
- After that unclean restart `logs/health-2026-12-10.jsonl` held 3 lines of null bytes; readers must skip unparsable lines.

## First harness run (2026-11-30)
- Accepted (RegistrationAck 0.3–4 s); no Error messages ever returned [verified: logs/sapient-2026-11-30.jsonl].
- Pi side of the 10:14 local stall: the TCP connection to the tap never closed (same socket 08:30 → 11:00+), 63 TCP
  retransmissions, all bytes eventually acked; the client kept sending (2 StatusReports/min + detections) with valid,
  increasing ULIDs. Harness side: backlog burst → harness burst bug (`../test-harness.md`) [verified: ss -ti on the Pi].
- Positions: readsb publishes a position in aircraft.json only after several consistent position messages
  (`--json-reliable`, default 1); single isolated positions seen on SBS port 30003 never reach main.py, so SAPIENT
  sends nothing for that aircraft. At most one record per aircraft per second (aircraft.json written and polled every 1 s)
  [verified: SBS capture vs logs/data-2026-11-30.jsonl].
- Reception is poor with the current antenna placement: ~100 accepted messages/min, noise −32 dBFS, signal −22 dBFS;
  aircraft ~8 km away delivered only one position [verified: /run/readsb/stats.json 2026-11-30].

## HTTP channels on the Pi (besides MQTT and SAPIENT)
- POST: `log_uploader.py` uploads `{"health": [...], "data": [...]}` log lines (`attempted_at`, `topic`, `sent`, `payload`)
  every 30 min to the command center's `/api/cuas/devices/logs/<serial>`; backlog resent in 30-min slices.
  Since 2026-11-30 over **HTTPS (443)** to the internet-hosted command center; answers 201 [verified: uploader journal].
  A 401 window is kept and resent after the login is fixed (verified the same day).
- GET: `log_api.py` serves `/api/cuas/devices/logs?device=<serial>&since=…Z&until=…Z` (Basic auth, half-open window,
  400 on any other parameter). Bound to 127.0.0.1:8101; the command center calls it through **sensor-hub** (Pi :8090,
  `sensor-hub` repo), which forwards the request and its login unchanged. Interface details: Pi repo `docs/CONNECTION.md`.

## Logins and where they live (Pi repo; values never here)
- MQTT publish: `pi-config/broker.json` → `publisher` (the sensor account `cuas_pi5adsb01`, publish rights on
  `cuas/devices/PI5-ADSB-01/#`). HTTP POST: `broker.json` → `log_upload` (falls back to `publisher`).
  GET logs: `broker.json` → `log_api` (falls back to `cuas_<serial>` / `c2lynx_<serial>`). All applied by `./update`,
  which writes `credentials.env`; services read it at start. `log_api` keys in `config.json` are ignored.
- MQTT transport: **`mqtts://…:8884`** since 2026-12-01 (`broker.json`: `port: 8884`, `tls: true`, `ca_file: null` =
  system roots, ISRG Root X1/X2 present; hostname checked; NTP synced via systemd-timesyncd). QoS 1 PUBACK Success on
  data and health over TLS [verified: Pi 2026-12-01]. No code change was needed (`main.py` calls `tls_set()` when `tls`).

## Observed data [verified: received-2026-11-10.jsonl, health-2026-11-10.jsonl]
- Aircraft topic `c2lynx/adsb/v1/pi5-adsb-01/aircraft`; envelope fields `kind`, `source_id`, `sent_at`.
- Payload fields include: address (ICAO), callsign, latitude, longitude, altitude_baro_m, altitude_geom_m,
  ground_speed_kmh, track_deg, vertical_rate_ms, squawk, on_ground, emergency, rssi_dbfs, nic, nac_p, sil, source_type.
- Only 95 of 198 aircraft messages had a position; many `source_type: mode_s` without lat/lon (normal).
- 8 messages also appeared on `cuas/espacio-aereo` from 16:31 — second namespace, unexplained.
- Health: `readsb` reported `activating` in 373 of 545 heartbeats, stuck for long periods (08:08–09:22, 09:22–10:12, 10:13–11:15)
  → check `journalctl -u readsb`. `clock_synced: true`.

## Original plan (draft, superseded by the section above where they differ)
- Input: originally the MQTT feed; implemented inside main.py instead.
- Output: own SAPIENT node (own stable node_id) connecting as client to the fusion node (harness now, c2lynx later).
- Harness target ready on the test PC: TCP :14101 (tap) → SDA :14006 (ASM2 slot, no database) [verified: set up 2026-11-26].
  How to connect, session, validation rules and acceptance test: `../sapient-sensor-node.md`.
- Node definition: NODE_TYPE_PASSIVE_RF, node_sub_type "ADS-B" (the Scout uses PASSIVE_RF / "RemoteID") [inferred choice].
- Mapping draft [inferred unless tagged]:
  - address (ICAO) → `id`; stable ULID per ICAO → `object_id`.
  - latitude/longitude → Location y/x (x = longitude), LAT_LNG_DEG_M.
  - altitude_geom_m → z with datum WGS84_E (ADS-B geometric altitude is ellipsoidal); altitude_baro_m → object_info.
  - ground_speed_kmh / 3.6 and track_deg → ENU east = v·sin(track), north = v·cos(track); vertical_rate_ms → up_rate.
    The harness rejects an east/north rate of exactly 0.0 → omit the velocity when stationary [verified: ENUVelocityValidator.cs].
  - NACp/NIC → location errors; callsign, squawk, rssi_dbfs, on_ground, emergency, nic, nac_p, sil, source_type → object_info,
    each declared in the Registration (detection_report definitions, category OBJECT).
  - classification `Air Vehicle`, sub-class `Manned Fixed Wing` / `Manned Rotary Wing` when the emitter category allows it
    (harness taxonomy names, see `../sapient-sensor-node.md`); detection_confidence < 1.0 (spoofable).
- Mode S messages without position cannot become a valid DetectionReport: location or range_bearing is mandatory
  [verified: DetectionReportValidator.cs] → skip them (or a later decision on a range-less report).
- Report every new position of every aircraft, including aircraft on the ground or hovering (lesson from the Scout).
- When an aircraft stops being received, optionally send a last report with `state` "lost" [inferred: proto comment].
- Validate against the Dstl harness before c2lynx.
