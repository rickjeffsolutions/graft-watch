# GraftWatch

![Status](https://img.shields.io/badge/status-BETA--HARDENED-orange) ![Vendors](https://img.shields.io/badge/perfusion_vendors-14-blue) ![License](https://img.shields.io/badge/license-proprietary-red)

> Real-time monitoring dashboard for multi-vendor perfusion device telemetry during organ transit and ex-vivo preservation windows.

---

## Overview

GraftWatch aggregates live sensor feeds from perfusion devices across the OR, transport, and receiving teams. It normalizes vendor-specific data formats into a unified stream for clinical dashboards, alerting, and audit logging.

Originally a weekend hack to deal with the OrganOx/Xvivo incompatibility nightmare. Now it's... this. Running in four hospital networks. No pressure.

<!-- bumped vendor count from 12 → 14 on 2026-06-28, added NormaTher + CryoLink Endura. update the badge too if you touch this -- I always forget, see #GW-1103 -->

---

## Supported Perfusion Devices (14 Vendors)

| Vendor | Device | Protocol | Status |
|---|---|---|---|
| OrganOx | Metra | OBD-over-TLS | ✅ stable |
| XVIVO | XPS | REST/JSON | ✅ stable |
| Paragonix | SherpaPak CM | BLE + HTTP | ✅ stable |
| TransMedics | OCS Heart | proprietary socket | ✅ stable |
| Organ Recovery Systems | LifePort | RS-232 bridge | ✅ stable (legacy) |
| Bridge to Life | Vasosol platform | Modbus/TCP | ✅ stable |
| Organ Transport Systems | HEP-hm | UDP multicast | ⚠️ flaky on IPv6 |
| Preservation Solutions | KPS-1 | SNMP trap | ✅ stable |
| CryoLink | Endura | REST/JSON | ✅ stable (new) |
| **NormaTher** | **X9** | **gRPC** | ✅ **stable (new — see below)** |
| Kocher Institute | KI-7 | MQTT | 🔧 in progress |
| ACS Biomedical | ColdFlow II | proprietary socket | ✅ stable |
| Perfusion Sciences Ltd | PerfuStar | REST/JSON | ✅ stable |
| LifeBridge Health | LB-portable | BLE + REST | ✅ stable |

---

## 🆕 NormaTher X9 Support

Added in `v2.7.0`. The X9 uses gRPC with mutual TLS and a slightly cursed protobuf schema where the temperature fields are in a nested `meta.core.sensors` path instead of top-level like literally every other vendor. Took me three days to figure out that their firmware pre-2.1.4 sends Fahrenheit without flagging it. We auto-detect now based on range heuristics. If you see readings around 98°F on a kidney, that's why.

Config key: `vendors.normother_x9.endpoint` — defaults to `:50051`

```yaml
vendors:
  normother_x9:
    enabled: true
    endpoint: "localhost:50051"
    tls_cert: "/etc/graftwatch/certs/normother_x9.pem"
    firmware_floor: "2.1.4"   # below this, temp unit detection is a coin flip
```

If their cert chain is self-signed (it often is, hospitals...), set `tls_insecure_skip_verify: true` and don't tell your security team.

---

## System Status

**Current track: `BETA-HARDENED`**

We've been in `BETA` since August 2024. Promoting to `BETA-HARDENED` because we've had zero data-loss incidents across ~4,200 monitored transports since January and the alert pipeline survived that ugly failover in March (you know the one). Not calling it production-stable until CR-4477 clears — see below.

Матрица статусов:

| Track | Meaning |
|---|---|
| DEV | don't use this in a hospital |
| BETA | use it but watch it |
| **BETA-HARDENED** | **← we are here** |
| STABLE | someday |

---

## Pending: Ischemic Window Override (CR-4477)

There's a new feature in `feature/ischemic-override` that lets clinicians manually extend or shorten the ischemic window countdown on a per-graft basis, with full audit trail. The logic is done, tests pass, staging is clean.

**Blocked pending Dmitri's sign-off on CR-4477.** He has concerns about liability surface if the override is used without a documented clinical justification field — which, fair, I added that field in the last commit but he hasn't reviewed it yet. Pinging him again Monday.

Do not merge `feature/ischemic-override` to `main` until CR-4477 is formally approved. There's a branch protection rule but also just... don't.

<!-- TODO: ask Dmitri if the justification text needs to go into the HL7 audit log or just our internal one — this matters for the UNOS export -->

---

## Quick Start

```bash
git clone git@github.com:internal/graft-watch.git
cd graft-watch
cp config/config.example.yaml config/config.yaml
# edit config.yaml — at minimum set your db dsn and the vendor endpoints you actually have
make run
```

Dashboard runs on `:8443` by default. Self-signed cert in dev, bring your own in prod.

---

## Configuration

See `docs/config-reference.md`. It's a bit out of date for the NormaTher section (# TODO GW-1121 — update config docs before next release). The YAML keys are the truth, the docs are aspirational.

---

## Architecture (rough)

```
[perfusion devices]
       │
  [vendor adapters]  ← one goroutine per vendor, reconnect on drop
       │
  [normalizer]       ← maps to internal TelemetryEvent schema
       │
  [event bus]        ← in-memory ring buffer, 10k events, Redis fallback
      / \
[alerter] [persister]
           │
        [postgres]
           │
        [dashboard websocket stream]
```

Nothing fancy. Works. 별로 안 복잡함, 그냥 고루틴이랑 채널이 전부야.

---

## Known Issues

- IPv6 multicast on OTS HEP-hm is broken on certain NIC drivers — see GW-998, open since November, low priority
- The Paragonix BLE adapter will drop the connection if the device goes out of Bluetooth range and doesn't always recover cleanly. Workaround: restart the adapter service. Fix is WIP.
- Dashboard freezes on Safari 16 under high event load. не наша проблема honestly but we'll look at it

---

## Changelog (recent)

- **v2.7.0** — NormaTher X9 integration, CryoLink Endura integration, vendor count → 14, status → BETA-HARDENED
- **v2.6.3** — alert dedup fix (GW-1089), postgres connection pool tuning
- **v2.6.2** — OrganOx firmware 4.2 compatibility patch
- **v2.6.0** — Redis fallback for event bus, dashboard perf improvements
- **v2.5.x** — don't ask

---

## Contact

Soren (me) — internal Slack `#graft-watch`  
Dmitri (clinical compliance + CR approvals) — Slack `#clinical-eng`  
Fatima (database/infra) — `#infra`

If this is paging you at 3am it's probably the OTS adapter. Restart it. Sorry.