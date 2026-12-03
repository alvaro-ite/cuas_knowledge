# System overview

## Components
| component | where | role | notes |
|---|---|---|---|
| Dronetag Scout | field, LAN | Remote ID receiver (BT4/5 LR, Wi-Fi Beacon/NAN) | outputs: MQTT, HTTP, SAPIENT (also Cloud v2, TAK, FlytBase, SafeSky — not used) |
| ADS-B service | Raspberry Pi (`pi5-adsb-01`) | readsb + own MQTT publisher | existing, independent service [verified: health capture 2026-11-10] |
| SAPIENT fusion hub | test PC, repo `sapient_hub` | our SAPIENT fusion-node server; sensors connect on :14200 | started 2026-12-01, see `fusion-hub.md` |
| sensor-hub | Raspberry Pi (same Pi), repo `sensor-hub` | single C2 entry point for GET logs on `0.0.0.0:8090`; routes `?device=<serial>` to that sensor's logs API (127.0.0.1:81xx) per `config/sensors.json` | working: `PI5-ADSB-01` → :8101, `D189C831D0375A719A` → :8102 [verified: repo, 2026-11-30] |
| scout-gateway | Raspberry Pi (same Pi as ADS-B), repo `DroneTag_Integration` | receives Scout MQTT (own Mosquitto :1884) + HTTP (:8095), raw logs, status page :8096, logs API 127.0.0.1:8102 behind sensor-hub :8090, log upload to C2 every 30 min | adapter/dedup/C2 publishing not started [verified: repo, 2026-11-30] |
| ADS-B SAPIENT node | Pi agent's repo | turns ADS-B data into a SAPIENT sensor node | starting |
| c2lynx | command center, **internet-hosted since 2026-11-30** (was LAN 192.168.1.81) | C2; consumes JSON over MQTT + HTTP log uploads | SAPIENT fusion-node support pending; host name in each sensor repo's config, not here |
| Dstl Test Harness | Windows test PC, closed LAN | SAPIENT compliance + stand-in for c2lynx / sensors | see `test-harness.md` |

## Network
- Sensors, Pi and test PC are on a **local network (LAN)**. Since 2026-11-30 the command center (c2lynx) is on the
  internet; the Pi reaches it outbound through the office router.
- Command-center ports as seen from the Pi network: MQTT over TLS **8884** for sensors (in use since 2026-12-01,
  server-only TLS with a Let's Encrypt certificate, user/password unchanged, TLS 1.3) [verified: Pi 2026-12-01];
  plain 1883 was used 2026-11-30 and is being retired; 8883 = the DJI broker, not for sensors; HTTPS **443** for the
  log upload (URL without port).
- Sensor TLS rules from the command center: trust the ISRG Root X1 (and X2) root only — never pin the server or
  intermediate certificate (renewed every 60–90 days); connect by host name (SNI, the IP fails); clock NTP-synced before
  connecting; TLS ≥ 1.2. Linux sensors already have the roots in /etc/ssl/certs.
  Port 8090 on the command center is filtered from the Pi network (timeouts) — do not use it.
- Inbound (command center → Pi GET logs): sensor-hub on the Pi :8090 is LAN-only; how the internet-hosted C2 reaches it
  (port forward, VPN, Tailscale) is an open question.
- sensor-hub behaviour [verified: sensor-hub repo, ADR 0001]: forwards path, raw query and `Authorization` unchanged and
  relays status, body, `Content-Type`, `WWW-Authenticate` unchanged; holds **no credentials**. Own answers only: 400 for
  missing/repeated/unknown `device` (before any login check), 404/405, 502 sensor unreachable, 504 sensor slower than
  `timeout_s`. Every 401 and other 400 comes from the sensor. Sensor logs APIs bind 127.0.0.1 on 8101–8199; adding a
  sensor = implement the contract (hub `docs/contract.md`) + one `sensors.json` entry + `make reload` (SIGHUP, no restart).
- A server port accepts many clients; two server programs cannot listen on the same port of one host.
- `127.0.0.1` binds only to the same machine; LAN access needs the LAN IP or `0.0.0.0` plus firewall rules.
- Check ports before binding: `ss -ltnp`. Typical readsb/web ports to avoid on the Pi: 30002/30003/30005, 80/8080/8504 [inferred: general knowledge, not checked on this Pi].

## MQTT topics in use
| topic | publisher | source |
|---|---|---|
| `cuas/devices/DronetagScout/data` | Scout | [verified: capture Antena2.json] |
| `cuas/devices/D189C831D0375A719A/{data,health}` | Scout (serial in topic), on the Pi's dedicated Mosquitto :1884 | [verified: scout-gateway logs 2026-11-19..30] — topic is configurable in the Scout |
| `cuas/devices/PI5-ADSB-01/data` | ADS-B service | [verified: QoS 1 PUBACK Success on the command center broker, 2026-11-30] |
| `cuas/devices/PI5-ADSB-01/health` | ADS-B service (retained) | [verified: same test] |
| `c2lynx/adsb/v1/pi5-adsb-01/{aircraft,health}` | ADS-B service until mid-November | no longer used |
| `cuas/espacio-aereo`, `cuas/espacio-aereo_health` | ADS-B service (same source_id) | [verified: same captures] — second namespace, origin unexplained |
- Proposed (not decided): RID output namespace `c2lynx/rid/v1/<node_id>/{uas,health}` mirroring the ADS-B one.
- Command-center broker permissions [verified: 2026-11-30]: each sensor needs **its own account with publish rights on
  `cuas/devices/<serial>/#`**. The "external access" accounts the command center hands out (e.g. for AI clients) are
  read-only on its UXV topics (`<uxv serial>/#`) and may publish only to `<uxv serial>/detections`; publishing sensor data
  with one is refused (`Not authorized` on a QoS 1 PUBACK). With QoS 0 that refusal is silent: the sensor logs
  `sent: true` while nothing arrives — verify a new account with one QoS 1 publish.
- The command center's own UXV topics use `<serial>/…` without the `cuas/devices/` prefix; our `cuas/devices/<serial>/…`
  topics are accepted as they are.

## SAPIENT connections (target)
- Each sensor is its own SAPIENT node with its own connection (decision: option A, see `sapient.md`).
- Ports: Scout-facing SAPIENT server port proposed **14001** (same as harness SDA default) so the Scout config only changes IP. c2lynx port: TBD.
- Today (harness on the test PC, LAN IP via DHCP): Scout → :14100, ADS-B node → :14101; details in `test-harness.md` [verified: 2026-11-26].
