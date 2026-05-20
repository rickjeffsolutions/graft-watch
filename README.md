# GraftWatch
> organ viability windows are not a spreadsheet problem, stop treating them like one

GraftWatch tracks donor organs in real time from procurement to implantation — chain-of-custody logging, ischemic time countdowns, perfusion telemetry, all of it, live. The moment a delivery timeline threatens viability, coordinators know. Every handoff and temperature deviation is immutably recorded so transplant centers can reconstruct exactly what happened, down to the minute.

## Features
- Real-time ischemic time countdown dashboards with configurable organ-specific viability thresholds
- Immutable chain-of-custody ledger capturing 47 discrete event types across the full procurement-to-implant timeline
- Live GPS integration with transport team mobile clients for ETA deviation alerts
- Perfusion machine telemetry ingestion with automated out-of-range flagging
- Reconstructible incident timelines — because when things go sideways, "I think" is not good enough

## Supported Integrations
TransMedics OCS, Paragonix SherpaPak, LifeNet Health API, MedSync Transport, OrganJet GPS, Epic transplant module, UNOS DonorNet, PerfusionCloud, FlightAware (charter ops), AirMed Connect, ColdChain IQ, HospitalIQ Bed Management

## Architecture
GraftWatch runs as a set of purpose-built microservices — ingestion, alert dispatch, timeline reconstruction, and the coordinator dashboard are all independently deployable and independently scalable. Event data is stored in MongoDB for its flexible document model and append-only write patterns that map cleanly to chain-of-custody semantics. Redis handles long-term audit log persistence so the immutable record layer stays fast and always available. The transport telemetry pipeline processes incoming GPS and perfusion streams through a lightweight event bus and fans out to WebSocket connections for sub-second dashboard updates.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.