# SolarGuard Mobile

**Status: independent mobile client planned; no app implementation yet.**

Part of [SolarGuard AI](https://github.com/Hari5681/SolarGuard-AI). This client will consume the same API as [SolarGuard Web](https://github.com/Hari5681/SolarGuard-Web), provided by the common [SolarGuard Backend](https://github.com/Hari5681/SolarGuard-Backend).

## Development gate
Backend API version and authorization must be reviewed first. A local Antigravity workspace has a newer reported v0.2 backend under review; wait for its verified publication. Select the mobile implementation approach only after the web/API milestone and the final demonstration requirements.

## Planned client responsibilities
- Authenticated panel status and historical charts.
- Fault and notification history, AI inspection evidence, robot/dock and job status.
- Maintenance observations, recovery evidence and reports.
- Responsive offline read-only cache with timestamps and explicit stale state.
- No separate business-logic engine, direct database access or device credentials in the client.
- No physical motor or charging operation from the unvalidated prototype.

A phone's localhost is not the laptop's localhost. Real device connectivity requires a reviewed network/TLS and authorization design. Do not bypass the backend's localhost-only restriction.

No code, trained models, mobile tests, hardware measurements or new results are claimed in this initial handover.
