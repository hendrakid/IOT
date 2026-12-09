---
description: "Current work focus, recent changes, next steps, and active decisions. Read this to know where the project is RIGHT NOW before starting any task."
---

# Active Context — Smart Lock / Absensi RFID

## Current Focus

**Phase 9 — Security & Hardening + Testing** (In Progress)

Active work items:
- **MQTT hardware telemetry** — implemented (server subscriber, DB, SSE, firmware publisher, Docker Mosquitto)
- Authentication middleware live on all protected API routes
- Input validation via Zod schemas implemented on all endpoints
- Multi-page dashboard including `hardware.html` (live node status via MQTT → SSE)
- Rate limiting on `POST /api/scan` — implemented (`express-rate-limit`, `SCAN_RATE_LIMIT_*` env)
- Relay control implemented — GPIO 26, `include/relay.h`, unlock on access granted
- Servo actuator POC (ESP32-C3) — `include/actuator.h`, `ACTUATOR_TYPE` in `config.h`; GPIO 2 PWM; no relay/solenoid when servo is selected
- Servo reed close — servo mode stays unlocked after grant and locks on debounced reed close; blue LED pin is reserved for reed input
- OTA firmware management — planned, not implemented
- CI/CD pipeline — not yet created (`.github/workflows/` missing)
- Hardware docs — servo battery checklist and wiring reference updated for the ESP32-C3 standalone battery setup using the compact mini boost module; electrical ratings and A/B/C selector behavior remain unverified
- Firmware unit tests — `firmware/test/` empty
- FAQ documentation added at `docs/faq.md` for recurring issues and solutions

## Recent Changes (May 2026)

### MQTT implementation (complete)
- **Broker**: `docker-compose.yml` + `infra/mosquitto/` (Mosquitto on port 1883, anonymous dev)
- **Server**: `web/src/utils/mqttSubscriber.ts` — subscribes `smartlock/ap/+/telemetry` and `.../status`, upserts `access_point_status`, broadcasts SSE
- **Stale job**: `web/src/utils/staleStatusJob.ts` — marks `online=false` when `last_seen_at` > 120s
- **DB**: migration `012_create_access_point_status.sql` — table `access_point_status`
- **API**: `GET /api/hardware/stream` (JWT via `?token=`), access points list includes `status`
- **Firmware**: `firmware/include/mqtt.h` — PubSubClient, periodic telemetry (60s), LWT offline on disconnect
- **Scripts**: `npm run mqtt:test`, `node scripts/verify-mqtt-status.mjs`
- **Docs**: README architecture diagram, `web/docs/api.md` MQTT section updated

### Prioritas tinggi (May 2026 — complete)
- **Rate limit**: `web/src/middleware/scanRateLimit.ts` on `POST /api/scan` only
- **E2E**: `web/tests/e2e/scan.e2e.ts`, `web/tests/e2e/mqttHardware.e2e.ts`; `startBackgroundServices()` exported from `index.ts`; `processMqttMessage()` exported from `mqttSubscriber.ts`; `runStaleStatusTick()` exported from `staleStatusJob.ts`
- **Firmware deploy**: `firmware/include/config.h.example` + README checklist

### Prior integration (unchanged)
- `POST /api/scan` is the single ESP32 entry point for RFID (HTTP, no JWT)
- SSE scan stream with `?include=`, `?exclude=`, `?access_point_id=` filters
- Migration 011 — `access_point_id` on `attendance`

## Next Steps

### Prioritas menengah

1. **Unit tests (web)** — `hardwareBroadcast`, `staleStatusJob`

### Prioritas rendah

3. **OTA firmware** — planned endpoints in `api.md`, not built
4. **HTTPS** — production reverse proxy
5. **CI/CD** — GitHub Actions (build, test, lint); `.github/workflows/` not yet created
6. **Hardware docs** — expand the servo battery checklist with measured runtime and final enclosure schematic
7. **Firmware unit tests** — PlatformIO Unity tests in `firmware/test/`
8. **FAQ maintenance** — keep `docs/faq.md` updated with repeated issues and fixes

## Active Decisions & Considerations

| Decision | Rationale |
|----------|-----------|
| `POST /api/scan` has no JWT | ESP32 cannot store rotating tokens; rate-limited instead |
| HTTP for scan, MQTT for telemetry | Request/response for access; push for heartbeat/metrics |
| SSE uses `?token=` query param | `EventSource` cannot set request headers |
| MQTT optional on server | Subscriber disabled if `MQTT_URL` unset or `MQTT_ENABLED=false` |
| `MQTT_BROKER_HOST` on ESP32 | Must be LAN IP of broker machine — ESP32 cannot use `localhost` |
| UI + server stale threshold | 120s — `isNodeOnline()` in `app.js` + `staleStatusJob` |
| Relay GPIO 26, active LOW, energize-to-unlock (NO+COM) | Verified from relay hardware photo |
| Actuator selected at compile time (`ACTUATOR_TYPE`) | Relay remains default; SG90 servo is C3 POC only |
| OLED omitted on ESP32-C3 (`DISPLAY_ENABLED=0`) | Too few GPIOs; GPIO8/9 stay free. DevKit V1 still uses SSD1306. Status via Serial/LED/buzzer |
| Servo C3 GPIO 2, 0° locked / 90° unlocked | Same pin as relay IN so both cannot be wired together |
| Servo reed input | Former blue LED pin: GPIO 3 on C3 / GPIO 27 on DevKit; normally-open switch to GND with `INPUT_PULLUP` |
| Servo closing behavior | No timed auto-lock; lock on debounced reed closed event, with explicit boot/denied/error locking retained |
| Fail-to-locked on any error | Security — unknown state must not grant access |
| Card UIDs stored as UPPERCASE hex | ESP32 and API both normalize to uppercase |

## Important Patterns

- All async route handlers use `try/catch → next(err)` pattern
- Zod validation runs at middleware level, before controllers
- Migrations numbered `001_` … `012_` — never skip or edit applied migrations
- `millis()`-based timing in firmware — never `delay()` in production loop
- `loopMqtt()` called at start of `loop()` — non-blocking, before RFID handling

## Known Blockers

- **PlatformIO PATH**: Use full path `C:/Users/DELL/.platformio/penv/Scripts/pio.exe` if `pio` not in shell PATH

## Learnings & Insights

- OLED pin order: GND (1), VDD (2), SCK (3), SDA (4) — SCK = I2C SCL → GPIO 22
- MFRC522 RST on GPIO 4; IRQ unconnected (polling mode)
- MQTT test script must `clearTimeout` + `process.exit(0)` after publish — otherwise false timeout exit code
- Relay: always fail to LOCKED on error
- Servo SG90: GPIO 2 PWM; do not share the pin with relay; stall current needs a dedicated 5V rail
