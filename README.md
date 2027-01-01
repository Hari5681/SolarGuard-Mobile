# SolarGuard Mobile

**Status: independent mobile client planned; no app implementation yet.**

Part of [SolarGuard AI](https://github.com/Hari5681/SolarGuard-AI). This client will consume the same API as [SolarGuard Web](https://github.com/Hari5681/SolarGuard-Web), provided by the common [SolarGuard Backend](https://github.com/Hari5681/SolarGuard-Backend).

## Current verified backend contract (v0.6 + Phase 02 `SG-ROBOT`)
- **OpenAPI 3.1 contract:** `GET /api/v1/openapi.json` (`protocol/openapi.json`, API version `0.6.0`, envelope version `"0.1"`, SQLite schema v7).
- **Local backend bind policy:** `backend.server` remains strictly localhost-only (`127.0.0.1:8765`).
- **Device LAN ingestion gateway:** `backend.gateway` exposes only `GET /api/v1/health` and `POST /api/v1/ingest` to private RFC1918 LAN clients with TLS support. Mobile apps must **not** call `backend.gateway` for operator reads; future real-device mobile connectivity requires a TLS reverse proxy in front of authenticated operator routes.
- **Auth:** `POST /api/v1/auth/login` -> `Authorization: Bearer <token>`. Never store ESP32 `sgd_...` device credentials inside the mobile client.
- **Origin separation:**
  - `GET /api/v1/status?origin=device` (default) — real hardware telemetry only.
  - `GET /api/v1/status?origin=simulated` — synthetic simulations only; never render as real hardware measurements.
  - `GET /api/v1/events/stream?origin=device&interval=2&max_events=30` — SSE real-time stream (with authenticated polling fallback).
- **Connectivity states (`connectivity.robot.status`):** `online` (<= 20 s), `stale` (20–60 s), `offline` (> 60 s), `unknown`.

## Phase 02 `SG-ROBOT` fields (`status.robot`)
When `origin=device` receives `robot.status` from `SG-ROBOT`, render these nullable fields honestly (`null` = `"Unavailable"`, never `0`):
- `distance_cm` (HC-SR04 ultrasonic distance in cm; `null` when `hcsr04_ok=false`)
- `roll_deg`, `pitch_deg` (MPU6050 tilt in degrees; `null` when `mpu6050_ok=false`)
- `obstacle`, `obstacle_warning`, `tilt_warning`, `sensor_fault`
- `mpu6050_ok`, `hcsr04_ok`, `led_green_on`, `buzzer_active`
- `quality` (`valid` | `invalid` | `stale` | `unknown`), `reason_codes` (e.g. `MPU6050_DISCONNECTED`, `HCSR04_TIMEOUT`, `OBSTACLE_DETECTED`, `EXCESSIVE_TILT`, `MOTORS_DISABLED`)
- `time_quality` (`synced` | `unsynced`), `source_time_utc`, `received_at`
- `motor_control_enabled` (always `false`; `POST /api/v1/command` always returns `403 HARDWARE_ACTUATION_DISABLED`)

## Planned client responsibilities
- Authenticated panel status and historical charts.
- Real-time `SG-ROBOT` connection status (`online`/`stale`/`offline`), distance, roll/pitch, warnings, sensor faults, and last telemetry timestamp.
- Fault and notification history, AI inspection evidence, robot/dock and job status.
- Maintenance observations, recovery evidence and reports.
- Responsive offline read-only cache with timestamps and explicit stale state.
- No separate business-logic engine, direct database access or device credentials in the client.
- Physical movement, cleaning, and charging controls remain hard-disabled.

A phone's localhost is not the laptop's localhost. Real device connectivity requires a reviewed network/TLS and authorization design. Do not bypass the backend's localhost-only restriction.

No mobile app code, compiled app binary, trained models, or hardware test claims are included in this documentation update.
