# Dronetag Scout

## Outputs
- MQTT: working, continuous detections. Topics `cuas/devices/<sn>/data` and `cuas/devices/<sn>/health`
  (sn `D189C831D0375A719A`), continuously since 2026-11-19 [verified: scout-gateway raw logs `logs/mqtt/`].
  The older capture used `cuas/devices/DronetagScout/data` [verified: Antena2.json] → topic is configurable in the Scout.
- HTTP: working, continuous detections [verified: scout-gateway raw logs `logs/http/`, 2026-11-19..30]:
  - Client `User-Agent: Dronetag-SCOUT/4.4.0`, `Content-Type: application/json+odid`, HTTP Basic auth supported,
    one JSON message per POST (no batching seen).
  - Reachability probe: `HEAD /` every ~25 s with empty body; if it gets 404 the Scout sends no POSTs at all.
    Answer it 200.
  - Health: `POST <configured health URL>` (we use `/<sn>/health`); body identical to the MQTT health message.
  - Data: body identical to the MQTT data message. On our Scout it arrives as `POST /` because its data URL
    is misconfigured (should be `/<sn>/data`); fix pending in the Scout settings. Gateway logs these as `unknown` + 404.
  - Same messages on both paths: 2026-11-30 1196 data / 4058 health on each path, one-to-one.
- MQTT and HTTP run simultaneously [verified: user, 2026-11-26].
- GET logs (C2 pull): scout-gateway serves `/api/cuas/devices/logs?device=<sn>&since=…Z&until=…Z` on 127.0.0.1:8102,
  same contract as the ADS-B `log_api.py`; the C2 reaches it through sensor-hub (Pi :8090). Login: repo
  `config/service.json` → `logs_api` {username, password}; empty = `cuas_<sn>` / `c2lynx_<sn>` (in use on 2026-11-30);
  applied by `make restart`. Not the same login as `log_upload` (Pi → C2 POST) [verified: DroneTag_Integration repo].
- SAPIENT: native output; Scout connects as TCP client to the fusion node (harness SDA or our server).
  node_id `d05e1c85-95ce-55d5-9176-4813e8a43653`, constant across reconnects; name "Dronetag Scout D189C831D0375A719A",
  short_name "SCOUT-719A" [verified: Registration via SapientTap, 2026-11-26].

- SAPIENT TLS settings [verified: Scout settings page, labels reported by user 2026-12-15]: Secured (TLS on/off); Verify Server Cert (off = accept self-signed/expired); Verify Server Domain/IP (CN check); Server CA Certificate (PEM, overrides standard CAs); Client Certificate (PEM, "for client authentication"); Client Private Key (PEM); Client Key Password ("password for the client's private key"). So the password only unlocks the Scout's own key and is never sent: the Scout has **no way to send a login over SAPIENT**; it can authenticate only with a TLS client certificate. Not tested yet. Its Registration carries no envelope `additional_information` with the current settings [verified: sapient_hub logs, 2026-12-10].

- Hub login (2026-12-15): the Scout now connects from 172.16.20.30 (was 192.168.1.55). Rejected at 14:41 UTC
  (`Missing_Credentials`, before the whitelist); accepted via the hub's node_id whitelist at 15:20 UTC.
- **After the server drops the connection (hub restart 15:20:50 UTC), the Scout reconnects every ~30–60 s but sends
  nothing at all** — no Registration, not even its 10 s StatusReports — so the hub's 30 s registration timeout closes
  each attempt (5 silent connections seen, 15:21–15:27). Re-saving the Scout's SAPIENT settings in its web UI fixed it:
  Registration at 15:28:06 UTC, accepted, StatusReports every 10 s again [verified: sapient_hub log + console;
  settings save: user report]. So the Scout sends its Registration only when its SAPIENT output is (re)started, not on
  an automatic reconnect [inferred from one occurrence]. Consequence: after every hub restart or network drop the
  Scout stays out until someone saves its settings. Not yet reported to Dronetag. Open: does it send anything if the
  server waits longer than 30 s?

## Observed SAPIENT behaviour [verified: SapientTap logs sapient_tap_20261126-110519/-123604.jsonl, harness PC]
- Registration: NODE_TYPE_PASSIVE_RF / "RemoteID", icd "BSI Flex 335 v2.0", status_interval 60 s, mode "default",
  TRACK_WITH_RE_ID, only command COMMAND_TYPE_REQUEST "Registration", region REGION_TYPE_IGNORE, config_data Dronetag/Scout.
  Accepted by the harness, no validation errors.
- StatusReports every 10 s (not the declared 60 s), always `info: INFO_NEW`, `system: SYSTEM_OK`, fixed `node_location`
  (x = lon, y = lat, z 679.5 m, WGS84_G).
- Saving settings in the Scout web UI → StatusReport `SYSTEM_GOODBYE`, disconnect, reconnect and re-register within ~50 ms (6 sessions seen).
- Does not wait for a Task: detections flowed with only RegistrationAck sent to it.
- Clock ~1.7–1.9 s ahead of the harness PC (RegistrationAck timestamp earlier than the Registration it answers).
  Caveat: that PC's clock is not synchronised (w32tm "Local CMOS Clock") and was 1.04 s **slow** on 2026-12-10, so part
  of this offset is the PC's. Against the synced PC on 2026-12-10 the Scout's timestamps were within ~0.1–0.15 s of
  real time (PC 0.16 s slow at the time) → the Scout's clock is fine [verified: sapient_hub log + w32tm, 2026-12-10].
- On our hub (2026-12-10): Registration passes the hub's validator; a "Status" Task is answered with TaskAck
  **TASK_STATUS_REJECTED**, reason "Task not supported by Dronetag Scout" (~80 ms); StatusReports every 10 s
  (SYSTEM_OK, INFO_NEW) [verified: sapient_hub logs/d05e1c85-…/sapient-2026-12-10.jsonl].
- DetectionReports come in pairs: aircraft (`Air vehicle` / `UAV rotary wing`, with enu_velocity, `id` = UAS ID) and
  control station (`EM transmitter` / `UAS control station`, no z, `associated_detection` SIBLING to the aircraft).
  object_ids are deterministic per object (syntactically valid ULIDs; the pair shares a suffix). Message timestamp = RID
  timestamp (0.1 s steps). object_info: Technology, Operator ID, UAS ID, Manufacturer, Model.
- Detected drone ~32 km from the Scout's reported `node_location` while MQTT RSSI was −38…−54 dBm (noise floor −96)
  → the Scout's configured position is probably wrong [inferred].
- MQTT `registration` field = drone maker/model lookup (e.g. DJI / M350 RTK), not SAPIENT [verified: MQTT log 2026-11-26].

- Burst: 73 StatusReports within one second (2026-12-14 09:47:02 UTC, one connection), 79 in that minute — looks like a queued backlog flushed at once [inferred]. Detection rate with one drone: 166 reports per object in 79 s (2.1 Hz, drone and control station each); busiest 60 s: 134 per object, 274 messages in total (202 in the busiest calendar minute) [verified: sapient_hub log 2026-12-14].

## Health message [verified: scout-gateway logs, 2026-11-30]
- Every ~10 s on both paths: `sn`, `timestamp` (epoch s), `receivers`, `last_observation`, `gnss_available`,
  `gnss_position` [lat, lon], `gnss_static`, `gnss_satellites`, `gnss_altitude`, `gsm`, `sensors[]`
  (per receiver module: `id`, `uid`, `source`, `state`, `tech: RemoteID`, `messages`, `filtered`, `last_message_at`).
- Our Scout has 3 modules: Wi-Fi (`RW1`), ESP32 and nRF52 (both `RD1`); the nRF52 reports 0 messages.

## Observed MQTT payload facts [verified: Antena2.json]
- Same drone reported by several Scout modules (different `recv_id` / `module_type`, per-module `counter`) → dedup needed.
- Cross-path dedup (MQTT vs HTTP): the same message can carry `odid.*.Timestamp` 100 ms apart on the two paths
  (32/982), so `(UASID, Location.Timestamp)` does **not** work across paths. Message identity that works:
  data `(sn, mac, counter, recv_id, module_id, msg_type)` within ±5 s of reception (981/982; `counter` wraps 0–255,
  repeats ≥18 s apart); health `(sn, timestamp)` [verified: scout-gateway logs 2026-11-19..24]. Track-level dedup still open.
- `Location.Timestamp` has no timezone, with `TimestampEstimated: true`; treated as UTC [inferred, not confirmed].
- Altitudes inconsistent in sample (AltitudeBaro 105, AltitudeGeo 5, Height 5, HeightType 0) → keep all, don't correct.
- Fields with undocumented meaning: `msg_type` (15 seen), `module_type`, `tech` (`WB` seen). (`registration`: see below.)
- Test drone: UAS ID prefix `1581...` (likely DJI) received via `tech: WB` (likely Wi-Fi Beacon) [inferred].
  → iPhone RID apps (Bluetooth only on iOS) won't see it; use Android or a Bluetooth-emitting simulator for cross-checks.

## Issue: SAPIENT output drops detections (cause unknown; waiting for Dronetag since 2026-12-10)
- Symptom: Registration/StatusReports arrive; few DetectionReports. The Scout's own per-protocol drop counter:
  SAPIENT keeps rising, MQTT constant → loss is inside the Scout's SAPIENT output path [verified: user, 2026-11-26].
- Tested against the Dstl harness with SapientTap in front of it (2026-11-26):
  - Not the harness: all 44 DetectionReports the Scout sent reached the DMM simulator, 0 validation errors [verified: tap + harness logs].
  - Not the session/ack (old hypothesis 1, ruled out): every session got the same RegistrationAck (acceptance true,
    destination_id = Scout node_id); sessions with and without detections got identical acks; the Scout never re-registered within a session [verified: tap logs].
  - Not waiting for a start Task (part of old hypothesis 3, ruled out) [verified: detections arrived with no Task sent].
  - **Leading cause: the SAPIENT output only sends a detection while the target moves.** The 44 detections came in 3 bursts
    of 4–5 s during take-off, climb and descent; every sent aircraft detection had speed 0.25–5.5 m/s and a new position.
    At 11:42 UTC MQTT showed the same drone continuously (speed 0.0, position identical to 7 decimals) and the Scout sent
    0 SAPIENT detections in the same seconds [verified: tap log -123604 vs MQTT log]. Positioned-but-static RID messages are
    therefore not sent; the rising drop counter is probably these [inferred].
- Same with our own hub (2026-12-10): Registration + StatusReports every 10 s arrive, 0 DetectionReports, while the
  Scout's MQTT/HTTP outputs carry the drone [user report; hub log logs/d05e1c85-…]. So it does not depend on the server
  (harness or hub) or on the hub's rejected Status task (no task was sent on 2026-11-26).
- Movement test done (user, reported 2026-12-10): **still 0 SAPIENT detections while the drone moved** → the
  "only while moving" explanation does not hold now (on 2026-11-26, 44 detections did arrive in movement bursts).
  What changed since 2026-11-26 (settings, firmware, drone/RID technology) is not known [user report].
- Impact: a hovering or landed-but-powered drone disappears from a SAPIENT C2 although the Scout still receives it.
- 2026-12-14: SAPIENT detections **did** arrive at the hub: 332 DetectionReports 08:12:26–08:13:45 UTC (166 drone +
  166 control-station pairs, ~2.6 reports/s per object) while the drone sat almost still near the Scout (11 distinct
  positions within a few metres, z 0.5–9 m) — so neither "only while moving" nor "never" holds; what changed is not
  known [verified: sapient_hub logs/d05e1c85-…/sapient-2026-12-14.jsonl].
- Drone `z` with datum WGS84_G was 0.5–9 m while the Scout's own node_location z is 566 m → the drone z looks like
  height above take-off/ground, not geoid altitude [inferred]. Control-station reports carry no z and an
  `associated_detection` SIBLING pointing to the drone's object_id; enu_velocity only on 5 of 166 drone reports.
- Dronetag contacted by the user; waiting for their answer (2026-12-10). Evidence to give them: per-protocol counters,
  firmware version, SAPIENT settings, tap captures (2026-11-26), hub per-sensor log + MQTT log of the same minutes.

## Questions for Dronetag
Is there a setting to keep reporting stationary targets (minimum report rate / keep-alive)? Meaning of the drop counter;
declared status_interval 60 s vs actual 10 s; `info` always INFO_NEW; firmware known issues; ICDs for SAPIENT/MQTT/HTTP.
