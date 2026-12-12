**Category: SCANsat.** These nodes appear only when [SCANsat](https://forum.kerbalspaceprogram.com/topic/72679-1) is installed. Contract Configurator's SCANsat support is built into Contract Configurator itself; the player needs SCANsat installed too.

A contract that uses **any** of these nodes is exported to load **only in games with SCANsat** (`NEEDS[SCANsat]`), so it's silently skipped elsewhere instead of showing up as a broken contract.

| Node | Kind | In one line |
|---|---|---|
| [SCANsat: Scan Coverage](#scansat-scan-coverage) | Objective | Scan a body to a coverage |
| [Requires: SCANsat Coverage](#requires-scansat-coverage) | Requirement | Offer while a body's coverage is within a range |
| [Requires: SCANsat Location Scanned](#requires-scansat-location-scanned) | Requirement | Offer once a spot has been scanned |

The requirements below also have the options every requirement has (*Custom text*, *Part of group*, *Check while active*, and *Invert* where Contract Configurator allows it): see [Fields every requirement has](Nodes-Requirements#fields-every-requirement-has).

**Scan types:** AltimetryLoRes, AltimetryHiRes, Biome, Anomaly, AnomalyDetail, VisualLoRes, VisualHiRes, ResourceLoRes, ResourceHiRes.

---

## SCANsat: Scan Coverage

A body is scanned with a scan type to a coverage percentage. **Scans by any vessel count**, so it isn't tied to a vessel.

| Field | Default | Notes |
|---|---|---|
| Celestial body | Mun | |
| Scan type | AltimetryLoRes | |
| Coverage (%) | 80 | Above 0, up to 100 |

**Example:** *SCANsat - Kerbin Altimetry Survey*: Scan Coverage, Kerbin, AltimetryLoRes, 75%.

**Several scans:** put several Scan Coverage nodes under an **All Of** with *Same vessel for all* **off** (scanning doesn't need one vessel). See *SCANsat - Duna Survey*.

> **Screenshot Placeholder – `scansat-duna-graph.png`:** The *SCANsat - Duna Survey* template graph: All Of with three Scan
> Coverage branches, and the Requirement Group (Any Of) with three Requires: SCANsat Coverage nodes on the left.

---

## Requires: SCANsat Coverage

The contract is only **offered** while a body's coverage for a scan type is between a minimum and a maximum.

| Field | Default | Notes |
|---|---|---|
| Celestial body | Mun | |
| Scan type | AltimetryLoRes | |
| Minimum / Maximum coverage (%) | 0 / 100 | E.g. 0-70: only while less than 70% is mapped |

**Example:** the survey templates offer a contract only while the map is incomplete: Kerbin altimetry 0-70% with an objective of 75%. **Set the maximum below the objective**, or the contract may be offered when it's nearly done.

**Good to know:** Contract Configurator only checks this when **offering** the contract, not while it's active.

**Several maps:** put the requirements in a **Requirement Group** set to **Any Of** to offer the contract while *any* of the maps is incomplete (*SCANsat - Duna Survey*).

---

## Requires: SCANsat Location Scanned

The contract is only offered once a **spot** (latitude/longitude) on a body has been scanned with a scan type, or, with **Invert** on, only while it **hasn't** been.

| Field | Default | Notes |
|---|---|---|
| Celestial body | Mun | |
| Scan type | Anomaly | |
| Latitude / Longitude | 0 / 0 | -90 to 90 / -180 to 180 |

**Example:** "Investigate the anomaly": Requires: SCANsat Location Scanned (Mun, Anomaly, at the anomaly's coordinates) plus a Visit Location objective at the same spot. The contract appears once the player's scanners have spotted it.

## Related:

[Requirements](Nodes-Requirements) · [Visit Location](Nodes-Location-and-Orbit#visit-location)
