# 07 · Product Spec — Plantation OS + EUDR/DDS Module

## Three layers (how to frame the product)

1. **Operate** — existing GardenSuite engine, re‑skinned for coffee: face attendance, daily‑wage/piece‑rate payroll + PF/ESI, harvest weighing, processing, stores, MIS.
2. **Trace** — plot geo‑mapping, deforestation check, lot↔plot chain of custody, legality vault.
3. **Declare** — one‑click **DDS** to the EU TRACES system + the reference number that clears the shipment.

## Reuse map (the build size)

| Capability | Source | Effort |
|---|---|---|
| Attendance, payroll, PF/ESI, stores, MIS, mobile app | **reuse** | low (config) |
| Harvest weighing/lot → chain of custody | **repurpose** | low–med |
| Coffee processing (pulp/ferment/dry/cure) | **reskin** of factory module | med |
| Plot geo‑capture (point/polygon, offline) | **new** (extends mobile app) | med |
| Deforestation check | **integrate** (Whisp/GFW) | low–med |
| DDS + TRACES submission | **new** | med–high |
| Legality vault + retention/audit | **new** (light) | low–med |

## EUDR module — data model

- **Plot** — id, estate/grower link, **geometry (GPS point ≤4 ha; GeoJSON polygon >4 ha)**, area, land‑record ref, planting year, crop, **deforestation‑free status + evidence**, risk flag.
- **Grower/Supplier** (for exporters) — KYC, land docs → plots. (Estates: plots belong to the estate directly.)
- **Harvest lot** (you already have this) — weight, date, **→ plots** (the chain‑of‑custody link) → processing batch → export lot. Supports **mass‑balance** (a shipment reconciles to declared plots).
- **DDS** — commodity, HS code, quantity, the plot geolocations, supplier docs, declaration, TRACES reference number, status, 5‑yr retention.
- **Legality vault** — land/forest/labour docs. (Your payroll + PF/ESI output *is* part of the labour‑legality proof.)

## Field geo‑capture (extend the mobile app)

- Walk‑the‑plot **GPS point (≤4 ha)** or **polygon perimeter (>4 ha)**; photo + land‑record upload; **offline‑first** (poor connectivity in coffee belts); field‑agent assignment + progress (reuse worker‑assignment patterns).
- **Integrate, don't rebuild:** pull existing plots from the **Coffee Board "India Coffee App"** GeoJSON where growers are already registered; only capture the gaps.

## Deforestation risk check

- Screen each plot against open forest‑change data via the **Whisp API (WRI/FAO/NICFI — the de‑facto EUDR plot‑risk standard)** and/or Global Forest Watch / JRC Global Forest Cover 2020; store result + evidence. Don't build satellite analysis yourself — integrate the standard.

## DDS generation & TRACES

- Assemble plots + legality + lot mass‑balance → **generate the DDS payload**, export **TRACES‑compatible GeoJSON/XML**, capture the returned **reference number**, attach to the export lot, retain 5 years, full audit trail.
- For exporters: **batch** DDS across thousands of supplier plots — the high‑value, hard‑to‑copy capability.

## The synergy that makes it defensible

> Your existing **harvest‑weighing/lot module becomes the EUDR chain‑of‑custody spine.** Competitors bolt traceability on top and re‑key data; you capture it once at the scale and carry it to the DDS. Build everything else around that.
