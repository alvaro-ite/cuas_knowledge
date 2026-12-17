# C2LYNX SAPIENT intake ("sapient-bridge" = our `sapient_hub`)

Source: the C2LYNX team's design `docs/sapient/SAPIENT_DESIGN.md` (Spanish, outside git on their side), dated 2026-12-14,
received by the hub's author the same day [doc: SAPIENT_DESIGN.md]. Status there: design phase, no code on either side;
section 5 of that file holds open questions for the hub's author. Their file wins on what C2LYNX decided; this file
summarises it for our agents. Hub behaviour itself: `fusion-hub.md` and the hub repo's `docs/INTEGRATION.md`.

## Scope (user, 2026-12-17)
- The hub goes into the command center as a **communication module only, no sensor fusion**: SAPIENT hub as today,
  login against the command-center database, StatusReports/DetectionReports out over MQTT. Reference for the
  integrating agent: the hub repo's `docs/INTEGRATION.md` **version 2.0 (2026-12-17)**. The integrating agent builds
  the backend login and the MQTT output at the hook points listed there; explicit per-sensor state events
  (`cuas/devices/{serial}/status`, retained, plus a hub Last Will) are recommended instead of a fixed 60 s
  "no signal" rule; how the module is delivered is left to the integrator [user, 2026-12-17].

## What C2LYNX decided [doc: SAPIENT_DESIGN.md §1]
- The hub runs as a separate service `sapient-bridge` next to C2LYNX (Docker, built on the server from a commit that
  passed **their** CI; their CI pulls the hub repo with a read-only deploy key and checks the output contract).
- Purpose: get C2LYNX ready for SAPIENT sensors. **Scout and ADS-B stay on MQTT** (it carries more data); one path per
  sensor (MQTT, HTTPS or SAPIENT) so objects are never duplicated on the map.
- Output: the hub publishes every accepted StatusReport to `cuas/devices/{serial}/health` and every DetectionReport to
  `cuas/devices/{serial}/data` on C2LYNX's **internal** Mosquitto (service user for the hub), JSON:
  `{"serial", "node_id", "received_at", "message": <SapientMessage via MessageToDict, snake_case>}`. `cuas:watch`
  reads it with a new `Sapient` adapter; a sensor without `health` for 60 s shows "no signal" (no extra events).
- Scout drone `z` is treated as height above take-off (message says WGS84_G but 0.5–9 m with the Scout at 566 m).
- Object identity = `id` (ICAO / UAS ID); the Scout's pilot joins its drone via `associated_detection`.
- Tasks to sensors: out of scope (receive only).
- **TLS: terminated by nginx `stream` in front of the hub on 14200**, Let's Encrypt, like their 8883/8884. nginx also
  does `limit_conn` per IP and handshake/idle timeouts; only nginx sees the sensor's real IP (in its log).
  Volume DDoS: AWS Shield Standard. No fail2ban, no VPN.
- Configuration of everything new by **environment variables** (MQTT host/user/password, validation URL/token, limits);
  the hub repo should ship a `Dockerfile` and a pinned `requirements.txt`, keep `INTEGRATION.md` current and note
  what changes in each version.

## Sensor login (their proposal, contract still to agree) [doc: SAPIENT_DESIGN.md §2, §6]
- Credential = the sensor's existing C2LYNX login (`cuas_<serial>` + password, same as for MQTTS/HTTPS), sent in the
  Registration envelope's `additional_information` as `cuas_<serial>:<password>`, split at the **first** `:`. Only in
  the Registration; after acceptance the connection belongs to that sensor.
- Missing / empty / not starting with `cuas_` → reject without calling the backend.
- Otherwise the hub calls C2LYNX's internal API once per Registration (no cache, 5 s timeout): `POST` to
  `/api/internal/sapient/register` on nginx's internal-only port, header `X-Internal-Token` (shared secret file on the
  server), body `{"username", "password", "node_id"}`.
  Answers: 200 `{"serial": …}` accept; 401 bad credential / inactive / no `sapient` connection type; 409 node_id differs
  from the stored one; 429 too many attempts for that user; 403 bad internal token.
- Backend learns the node_id on first use (trust on first use, like SSH); a different node_id later is rejected until
  someone presses "forget node_id" in the sensor's page.
- Hub on 200: RegistrationAck `acceptance: true`, session tied to that `serial`. Anything else (other code, network
  error, > 5 s): RegistrationAck `acceptance: false` with a generic reason, **close the connection**, print a line
  `registro rechazado node_id=… motivo=<code>` (container output, for audit). Never accept "just in case".
  Hub as built (2026-12-15): audit line is `Registration Rejected node_id=<id> motivo=<code>` (English, user's choice);
  codes so far `Missing_Credentials` (no `cuas_…:…` text, backend not asked) and `401`; RegistrationAck reason always
  "Authentication failed" [verified: sapient_hub src/hub.py]. Credential check runs locally for now (test user), the
  backend call comes later.
- The password is never written: `additional_information` replaced by `***` in the JSONL; never on screen or in errors.
- Identity comes from the credential, never from what the Registration says about itself.
- They also asked for: cut a sensor sending more than N messages/s and refuse sessions above M (N, M configurable).
  The hub already has per-minute limits that scale with tracks and connection caps (`fusion-hub.md` → DoS limits);
  the per-IP cap must be raised or off behind nginx, since every connection then comes from nginx's IP [inferred].

## Answers we can already give from our data
- node_id stable: Scout `d05e1c85-…` constant across reconnects [verified: sensors/scout.md]; its UUID version digit is 5
  (name-based), consistent with being derived from its serial [inferred]. ADS-B node_id is fixed in the Pi config
  (`sapient.node_id`) [verified: sensors/adsb.md].
- Classes: ADS-B always `Air Vehicle` (capital V, no sub_class, confidence 0.9) [verified: hub log 2026-12-10, 2195
  reports]; Scout `Air vehicle` + sub_class `UAV rotary wing` (drone) and `EM transmitter` + `UAS control station`
  (pilot) [verified: hub log 2026-12-14]. Case differs between sensors → compare case-insensitively. Each of our
  sensors reports one kind of target; nothing in SAPIENT stops a sensor from reporting several.
- Scout pilot messages (2026-12-14, one drone, 166 pairs): every control-station report carried `UAS ID` in
  `object_info` (plus Technology, Operator ID, Manufacturer, Model, same as the drone report), had no `id`, and had
  the **same SAPIENT timestamp** as its drone report; only the pilot report has `associated_detection` (SIBLING →
  the drone's object_id) [verified: hub log 2026-12-14]. One drone, one day: not proven for all cases.
- Scout SAPIENT TLS: supported with custom PEM certificates, a password and a CA certificate [user, 2026-12-14];
  whether it can put custom text in `additional_information` is unknown (ask Dronetag). The Pi can (our code).
- Open for the contract: the Scout cannot send any login text over SAPIENT; its only password is the passphrase of its own TLS client key. It can authenticate only with a **TLS client certificate** [verified: Scout settings page, 2026-12-15]. So the Scout needs client-certificate checking (nginx `stream` or the hub itself doing TLS) and a way to map the certificate to `cuas_<serial>`; how nginx would pass the certificate identity to the hub is not known [inferred, to check].
