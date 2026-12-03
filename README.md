# Smart Lock / Absensi RFID — IoT Project

## Overview
This project is an IoT-based Smart Lock and Attendance system using RFID. It features an ESP32 microcontroller that reads RFID cards, displays status on an OLED, controls a relay (door lock), and sends attendance data via WiFi to a REST API backed by PostgreSQL. A web dashboard provides management and monitoring.

## Architecture

```
┌─────────────┐  WiFi/HTTP POST /api/scan   ┌──────────────────┐       ┌────────────────┐
│   ESP32     │ ────────────────────────────►│  REST API        │◄─────►│  PostgreSQL    │
│  + MFRC522  │◄──────── JSON ──────────────│  (Express.js)    │       └────────────────┘
│  + OLED     │                              └────────┬─────────┘
└──────┬──────┘                                       │
       │ MQTT publish (telemetry / status)            │ SSE /api/hardware/stream
       ▼                                              ▼
┌─────────────┐                              ┌───────────────┐
│ MQTT Broker │◄── subscriber (Node mqtt) ──│ Web Dashboard │
│ (Mosquitto) │                              │ (Frontend)    │
└─────────────┘                              └───────────────┘
```

- **HTTP** — RFID tap → access decision (`POST /api/scan`)
- **MQTT** — periodic node telemetry (`smartlock/ap/<id>/telemetry`) and LWT offline on `.../status`

## Folder Structure

```
/
├── firmware/          # ESP32 PlatformIO project
├── web/               # Express.js backend + web dashboard
├── docs/              # Documentation, schematics
└── .github/           # Copilot instructions, CI/CD
```

## Tech Stack

| Component      | Technology                                  |
| -------------- | ------------------------------------------- |
| Microcontroller| ESP32 DevKit V1 (Arduino/PlatformIO)        |
| RFID Module    | MFRC522 (SPI)                              |
| Display        | OLED 0.96" 128x64 SSD1306 (I2C)             |
| Actuator       | 5V Relay Module or SG90 servo              |
| Backend API    | Node.js + Express.js                        |
| Database       | PostgreSQL                                  |
| Web Dashboard  | HTML/CSS/JS (Alpine.js + Tailwind CSS)      |

## Key Features
- RFID-based attendance and access control
- Real-time status display on OLED
- Secure relay control for door lock
- RESTful API for attendance and user management
- Web dashboard for monitoring and admin

## Getting Started

### Firmware
- See `firmware/` for ESP32 code (PlatformIO)
- Copy `firmware/include/config.h.example` → `firmware/include/config.h` and set your values
- Build: `cd firmware && pio run`
- Upload: `cd firmware && pio run -t upload`
- Test: `cd firmware && pio test`

#### Firmware environment behavior

The selected PlatformIO environment determines the target board, source file, available libraries, and runtime behavior. `pio run` only builds the firmware; use `-t upload` to flash it to the board.

| Behavior | `esp32dev` | `esp32-c3-supermini` | `esp32-c3-standalone` |
| --- | --- | --- | --- |
| Board | ESP32 DevKit V1 | ESP32-C3 Super Mini | ESP32-C3 Super Mini |
| Source file | `src/main.cpp` | `src/main.cpp` | `src/main_standalone.cpp` |
| WiFi | Used | Used | Not used |
| HTTP API and database attendance | Used | Used | Not used |
| MQTT hardware telemetry | Used | Used | Not used |
| RFID access decision | Backend API | Backend API | Local UID whitelist in `include/whitelist.h` |
| OLED | Enabled | Disabled | Not used |
| Status feedback | OLED, LEDs, buzzer, Serial | LEDs, buzzer, Serial | LEDs, buzzer, Serial |
| Actuator default pin | GPIO 26 | GPIO 2 | GPIO 2 |
| Servo door-close input | GPIO 27 (blue LED pin) | GPIO 3 (blue LED pin) | GPIO 3 (blue LED pin) |
| Touch unlock | Enabled | Enabled | Enabled, without server validation |
| Network/API failure behavior | Check local whitelist; deny if not listed | Check local whitelist; deny if not listed | Not applicable; works offline |

Build a specific environment with one of these commands:

```bash
cd firmware
pio run -e esp32dev
pio run -e esp32-c3-supermini
pio run -e esp32-c3-standalone
```

The `esp32dev` and `esp32-c3-supermini` environments are online versions: RFID -> WiFi -> API -> access decision. If the API is unreachable or returns an error, they fall back to the local whitelist in `firmware/include/whitelist.h`; a UID not listed there remains denied. The `esp32-c3-standalone` environment always uses that local whitelist and does not send attendance data to the dashboard.

When `ACTUATOR_TYPE` is `ACTUATOR_SERVO`, a closed reed starts the configured close timeout (default 3 seconds). If the door opens before the timeout, the timer is canceled and the servo returns to locked only when the reed detects closed again. If the door stays closed, the servo locks when the timeout expires. The reed switch uses the former blue LED pin (GPIO 3 on ESP32-C3, GPIO 27 on ESP32 DevKit); disconnect the blue LED and wire the reed between that GPIO and GND.

#### Firmware deploy checklist
1. Find your PC **LAN IP** (`ipconfig` on Windows) — ESP32 cannot use `localhost`.
2. Start backend stack:
   - `docker compose up -d` (Mosquitto on port 1883)
   - `cd web && npm install && npm run migrate && npm run dev`
   - `web/.env`: `MQTT_URL=mqtt://localhost:1883` (server-side; broker on same PC)
3. Edit `firmware/include/config.h`:
   - `API_BASE_URL` → `http://<LAN_IP>:3000`
   - `MQTT_BROKER_HOST` → `<LAN_IP>` (same machine as broker in dev)
   - `ACCESS_POINT_ID` → `1` (default seed: "Pintu Utama") or your access point id
   - `MQTT_CLIENT_ID` → unique per device if multiple ESP32 units
4. Upload: `cd firmware && pio run -t upload` (or VS Code task **PlatformIO Upload**)
5. Serial monitor (115200): WiFi connected → `[HTTP] POST` status 200 → `[MQTT] Published telemetry`
6. Verify: tap RFID card; check `/dashboard` for scan events and `/hardware` for node online

### Backend
- See `web/` for Express.js API and dashboard
- Install: `cd web && npm install`
- Run: `cd web && npm run dev`
- Test: `cd web && npm test`

### MQTT (hardware telemetry)
1. Start broker: `docker compose up -d` (from repo root)
2. Set `MQTT_URL=mqtt://localhost:1883` in `web/.env` (see `web/.env.example`)
3. Run migrations: `cd web && npm run migrate`
4. Test publish: `cd web && npm run mqtt:test`
5. Firmware: see **Firmware deploy checklist** above

## Security
- `POST /api/scan` is rate-limited per IP (default 30 req/min; see `SCAN_RATE_LIMIT_*` in `web/.env.example`)
- Follows OWASP Top 10 practices
- Parameterized queries for all DB operations
- Input validation and sanitization
- API authentication required for data modification
- Secrets via environment variables (not committed)

## Testing
- Firmware: PlatformIO Unity test framework
- Backend: Jest + Supertest
  - Unit: `cd web && npm run test:unit`
  - E2E (PostgreSQL): `cd web && npm run test:e2e`
  - E2E MQTT (PostgreSQL + Mosquitto + `MQTT_URL`): `cd web && npm run test:e2e:mqtt`

## Documentation
- See `docs/` for wiring diagrams, schematics, further guides, and the FAQ.
- FAQ: `docs/faq.md`
- Servo battery checklist: `docs/servo-battery-checklist.md`

## Contributing
Pull requests are welcome! Please add tests for new features and follow the code style guidelines in `.github/copilot-instructions.md`.

## License
[MIT](LICENSE)
