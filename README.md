# cuas-knowledge — shared knowledge for the C-UAS sensor work

Shared, code-free knowledge base. Read by:
- the Claude Code agent on the PC (Scout gateway / SAPIENT server work),
- the Claude Code agent on the Raspberry Pi (ADS-B SAPIENT node work),
- the Claude.ai Project (synced from GitHub).

Each code repo stays independent; only knowledge lives here.

## Files (read the one relevant to your task; don't load everything)
| file | content |
|---|---|
| `system-overview.md` | components, roles, network, topics, ports, who talks to whom |
| `sapient.md` | SAPIENT (BSI Flex 335 v2.0) facts we verified, server and sensor behaviour contract, open questions |
| `test-harness.md` | Dstl Test Harness v5.2.4: constraints, TCP topology, how we use it |
| `sapient-sensor-node.md` | building a sensor node that connects to our harness: ports, session, validation rules, acceptance test |
| `fusion-hub.md` | our own SAPIENT fusion hub (repo `sapient_hub`): port, what to take from the harness, what to avoid, test partners |
| `c2lynx-sapient.md` | how C2LYNX will take in SAPIENT through our hub: their decisions, login contract, output topics, answers from our data |
| `sensors/scout.md` | Dronetag Scout: outputs, observed data, SAPIENT drop issue |
| `sensors/adsb.md` | existing ADS-B service on the Pi, observed data, plan for its SAPIENT node |
| `decisions.md` | dated decision and status log (newest first) |

## Rules for every agent
1. **Tag every fact with its source**: `[verified: <file/capture/code path>]`, `[doc: <document>]` or `[inferred]`.
   Never promote `[inferred]` to verified without evidence.
2. **When you change an interface or learn something another agent needs** (ports, node_ids,
   message content, a confirmed behaviour, a bug cause): update the relevant file here and add a
   line to `decisions.md`, in the same session. Commit and push this repo.
3. **Before starting work**: `git pull` this repo.
4. Don't put code, credentials, IPs of production systems or secrets here. Describe interfaces, not implementations.
5. Keep files short. Remove facts that are no longer true (and note it in `decisions.md`).

## Current status (2026-12-15)
- Scout → MQTT and HTTP: working, continuous detections; HTTP data URL still misconfigured in the Scout; Scout log upload to the internet C2 fails with 401 (`sensors/scout.md`, `decisions.md`).
- Scout → SAPIENT: connected to our hub; detections arrived on 2026-12-14 (one static drone, 2.1 Hz per object) after 0 on 2026-12-10; cause of the earlier drops unknown, Dronetag asked (`sensors/scout.md`); after a hub restart it stays silent until its SAPIENT settings are re-saved (2026-12-15).
- ADS-B SAPIENT node on the Pi: connected to our hub since 2026-12-10, logs in with username/password since 2026-12-15 (backoff after refusal); its SAPIENT log uses the hub's line format since 2026-12-17; reconnect storms seen, cause unknown (`sensors/adsb.md`).
- Own SAPIENT fusion hub: repo `sapient_hub` (GitHub `alvaro-ite/Sapient-Hub`), written by the user with Claude coaching; lessons 0–11 (both real sensors registered), DoS limits done 2026-12-14; sensor login live 2026-12-15: ADS-B Pi logs in with its password (tested), Scout admitted by a node_id whitelist until certificate login (`fusion-hub.md` → Sensor login).
- C2LYNX SAPIENT support: design phase on their side (2026-12-14): the hub runs next to C2LYNX behind nginx TLS, validates sensor logins against their backend and publishes to their internal MQTT; Scout and ADS-B stay on MQTT (`c2lynx-sapient.md`).
- Dstl Test Harness: installed and working without PostgreSQL, with a logging tap per sensor (`test-harness.md`).
- GET logs: sensor-hub on the Pi :8090 routes the C2's pull to ADS-B and Scout; both on default logins; reachability from the internet C2 open (`system-overview.md`).
