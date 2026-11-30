# Decision and status log (newest first)

Format: `YYYY-MM-DD – topic – decision/status – source`

- 2026-11-30 – GET logs logins – the C2's GET-logs login is checked by each sensor, never by sensor-hub (no credentials in the hub). Both sensors still use the default `cuas_<serial>` / `c2lynx_<serial>`. To change: ADS-B `broker.json` → `log_api` + `./update` (writes LOG_API_USERNAME/PASSWORD into credentials.env); Scout `config/service.json` → `logs_api` + `make restart`. Hub needs no change; the C2 must be given the new logins. – sensor-hub, Raspberry_FlightRadar, DroneTag_Integration repos.
- 2026-11-30 – sensor-hub – single GET-logs entry point on the Pi :8090, routing by `device` to each sensor's 127.0.0.1:81xx logs API (ADR 0001 in the sensor-hub repo, accepted 2026-11-24); working for `PI5-ADSB-01` and `D189C831D0375A719A`. – sensor-hub repo.
- 2026-11-30 – Scout log upload vs internet C2 – scout-logs-uploader now targets the internet-hosted command center (HTTPS) and gets **401** on every attempt (3/3, 11:37 UTC); backlog kept and retried each cycle. Needs a C2-issued login for the Scout serial. – scout-gateway uploader journal.
- 2026-11-30 – Scout HTTP format – recorded in sensors/scout.md: `HEAD /` probe, `application/json+odid`, body identical to MQTT, health on `/<sn>/health`; data still arrives as `POST /` (Scout data URL misconfigured). Cross-path dedup key (UASID, Location.Timestamp) replaced by message key (sn, mac, counter, recv_id, module_id, msg_type) ±5 s. scout-gateway runs on the Pi (system-overview.md). – scout-gateway logs + docs/estado_integracion.md.
- 2026-11-30 – Command center moved to the internet – ADS-B Pi now publishes MQTT plain on 1883 (8090 filtered; 8883 TLS available, not used yet) and uploads logs over HTTPS 443 (201). Sensor account `cuas_pi5adsb01` verified with QoS 1 PUBACK Success on `cuas/devices/PI5-ADSB-01/{data,health}`; the command center's external-access account was refused (`Not authorized`, silent with QoS 0). Open: TLS on 8883, how the C2 reaches the Pi's GET logs, Dronetag uploader not yet verified against the new host. – Pi journal + broker tests.
- 2026-11-30 – ADS-B SAPIENT stall fix – applied on the Pi: 16 KB send buffer + TCP_USER_TIMEOUT 20 s + 1 s send timeout → a stall drops the connection, then reconnect, re-register, current state; no backlog burst. Periodic re-registration not adopted for now. Harness burst bug itself still unpatched (PC side). – Raspberry_FlightRadar sapient/client.py.
- 2026-11-30 – ADS-B SAPIENT, Pi side of the stall – Pi socket to the tap stayed open throughout (63 retransmissions, all acked), so the Pi never reconnected or re-registered; its kernel send buffer held the 14-min backlog and released it as the burst. Pi fix proposed (pending decision): TCP_USER_TIMEOUT + small send buffer so a stall ends in reconnect + re-register + current state instead of a backlog. Also: single positions on SBS :30003 never reach aircraft.json (readsb reliability filter); poor reception with current antenna. – sensors/adsb.md.
- 2026-11-30 – ADS-B → harness first run – Registration accepted; 135 detections + 88 status reports reached the DMM with no validation errors until 10:14 local. Then the Pi→PC TCP stream stalled 14 min (no Wi-Fi drop logged on the PC), the backlog arrived in bursts and hit the harness burst bug (test-harness.md): the ADS-B SDA forwarded nothing after that. Not a Pi message-format problem. – tap log sapient_tap_20261130-092835.jsonl, Log-SDA 14006.

- 2026-11-30 – Operator guide – PDF for running the harness as SAPIENT receiver for Scout (:14100) and ADS-B Pi (:14101), in the harness repo `docs/`. The Pi's `sapient/` code was not on GitHub (origin/main) on this date, so the guide does not name the Pi's target-address config keys. – harness repo docs/.

- 2026-11-26 – ADS-B SAPIENT node – implemented inside the Pi's main.py (folder `sapient/`, off by default), same records as MQTT; node_id `c6992234-fd97-4959-95c3-fd06f68be85a`; harness acceptance test pending. – Raspberry_FlightRadar sapient/.
- 2026-11-26 – Knowledge repo name – folder and GitHub repo are `cuas_knowledge` (underscore); an import of `../cuas-knowledge/README.md` loads nothing → use the underscore path in each repo's CLAUDE.md.
- 2026-11-26 – Sensor node guide – new `sapient-sensor-node.md`: ports, session, harness validation rules, acceptance test for our own sensor nodes. – harness code + captures.
- 2026-11-26 – ADS-B harness target – ASM2 slot prepared: SDA :14006 without database, tap :14101 (`Start ADSB DataAgent.bat`, `Start Tap ADS-B.bat`). – test PC.
- 2026-11-26 – Scout SAPIENT drops – harness and RegistrationAck ruled out; leading cause: Scout sends SAPIENT DetectionReports only while the target moves (static drone on MQTT, 0 SAPIENT detections). Confirm by moving the drone. – tap captures vs MQTT log.
- 2026-11-26 – Scout SAPIENT node_id – `d05e1c85-95ce-55d5-9176-4813e8a43653` (stable across reconnects). – Registration capture.
- 2026-11-26 – Test Harness setup – no PostgreSQL (empty DatabaseName), en-GB pinned in code, Smart App Control off, SapientTap proxy in front of each SDA. Replaced the [inferred] "enable validation on the SDA" note with verified behaviour (DMM validates and returns Error messages). – test-harness.md.
- 2026-11-26 – SAPIENT start/stop tasks – encoding answered from harness templates (`command.request` "Start"/"Stop", control START); removed from open questions. – Default.Task.Request.*.json.

- 2026-11-26 – Knowledge sharing – shared `cuas-knowledge` repo (no shared code); each code repo imports its README; Claude.ai Project syncs it from GitHub.
- 2026-11-26 – Scout SAPIENT drops – localised to the Scout's SAPIENT output (its own per-protocol counter: SAPIENT rising, MQTT constant). Hypotheses and next tests in sensors/scout.md.
- 2026-11-26 – Scout MQTT + HTTP – both working simultaneously, continuous detections.
- 2026-11-26 – Test Harness – installed and working; topology and constraints in test-harness.md.
- 2026-11-26 – SAPIENT framing – confirmed in Dstl harness code: 4-byte LE length + protobuf.
- 2026-11-26 – Own SAPIENT fusion-node server – being built (PC agent); contract in sapient.md.
- 2026-11-26 – Upstream connection model – option A: one SAPIENT connection per sensor node, same c2lynx port.
- 2026-11-26 – Pi as SAPIENT relay – Scout and ADS-B each a SAPIENT node towards c2lynx; ADS-B consumed read-only from MQTT.
- 2026-11-26 – SAPIENT adoption – evaluate as output to c2lynx; keep MQTT until c2lynx supports SAPIENT.
- earlier – Scout gateway repo – Scout-only scope; dual ingestion MQTT + HTTP into one adapter; raw logging; dedup (UASID, Location.Timestamp) provisional (superseded 2026-11-30).
