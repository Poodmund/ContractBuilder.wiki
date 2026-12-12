**Category: RemoteTech.** These nodes appear only when [RemoteTech](https://forum.kerbalspaceprogram.com/topic/139167-1) is installed. Contract Configurator's RemoteTech support is built into Contract Configurator itself. A contract that uses any of these nodes is exported to load **only in games with RemoteTech**.

| Node | Kind | In one line |
|---|---|---|
| [RemoteTech: Has Antenna](#remotetech-has-antenna) | Objective | The vessel has RemoteTech antennas of a type and range |
| [RemoteTech: KSC Connection](#remotetech-ksc-connection) | Objective | The vessel is (or isn't) connected to the KSC |
| [RemoteTech: Signal Delay](#remotetech-signal-delay) | Objective | The signal delay to the KSC is within a range |
| [RemoteTech: Connected to Vessel](#remotetech-connected-to-vessel) | Objective | The vessel is (or isn't) connected to another vessel |
| [RemoteTech: Network Coverage](#remotetech-network-coverage) | Objective | The network covers a body to a percentage |
| [Requires: RemoteTech Coverage](#requires-remotetech-coverage) | Requirement | Offer while the coverage of a body is within a range |
| [Requires: RemoteTech Active Range](#requires-remotetech-active-range) | Requirement | Offer once the network's active antennas reach a body |

The requirements below also have the options every requirement has (*Custom text*, *Part of group*, *Check while active*, and *Invert* where Contract Configurator allows it): see [Fields every requirement has](Nodes-Requirements#fields-every-requirement-has).

**Stock CommNet or RemoteTech?** In a RemoteTech game, the stock [Vessel Has Antenna](Nodes-Vessel#vessel-has-antenna) is replaced by RemoteTech's check. Contracts using **Vessel Has Antenna** load only *without* RemoteTech; contracts using **RemoteTech: Has Antenna** load only *with* it. Don't use both in one contract.

---

## RemoteTech: Has Antenna

The vessel has RemoteTech antennas: a number of them, of a type and range, optionally able to reach the active vessel or a body.

| Field | Default | Notes |
|---|---|---|
| Antenna type | Any | Any, Dish, Omni |
| At least / At most this many | 1 / 0 | 0 = no limit |
| Minimum / Maximum range (km) | 0 / 0 | 0 = no limit |
| Range must reach | Anything | **Anything** (no target check), **ActiveVessel**, **CelestialBody** |
| Celestial body | Kerbin | For "Range must reach: CelestialBody" |

**Example:** *RemoteTech - Mun Relay Satellite*: "Dish That Reaches Kerbin": Dish, at least 1, must reach CelestialBody Kerbin.

---

## RemoteTech: KSC Connection

The vessel has a connection to the KSC (**Connected** on) or does **not** have one (off; e.g. "go behind the Mun and lose the signal").

**Example:** *RemoteTech - Duna Probe Uplink*: in Duna orbit, Connected to the KSC.

## RemoteTech: Signal Delay

The vessel's signal delay to the KSC is within a range, in seconds. Set a minimum, a maximum (0 = no limit), or both.

**Example:** *RemoteTech - Duna Probe Uplink*: "Signal Delay of 20 s or More" (minimum 20), which proves the probe is far away *and* connected.

## RemoteTech: Connected to Vessel

The vessel has (or, with Connected off, does not have) a connection to **another vessel**: one picked under *Connected to* (a spawned vessel or a Contract Vessel).

**Example:** "Link the lander to the relay": Connected to Vessel, vessel = active, Connected to = Contract vessel *Mun Relay*.

## RemoteTech: Network Coverage

The player's RemoteTech network covers a body to a percentage. **Any of the player's vessels count.**

**Example:** *RemoteTech - Kerbin Relay Network*: cover Kerbin 90%.

---

## Requires: RemoteTech Coverage

Offer the contract only while the network's coverage of a body is between a minimum and a maximum.

**Example:** *RemoteTech - Kerbin Relay Network* is offered while Kerbin is covered 0-80%.

## Requires: RemoteTech Active Range

Offer the contract once the network's **active** antennas reach further than a range at a body, or, with **Invert** on, only while they **don't**.

| Field | Default |
|---|---|
| Celestial body | Mun |
| Range (km) | 1000 |
| Invert | off |

**Example:** *RemoteTech - Mun Relay Satellite*: inverted, 12,000 km at the Mun: "offer this while the network can't reach the Mun yet".

![The *RemoteTech - Mun Relay Satellite* template: the All Of with New Vessel, Has Antenna, KSC Connection and Reach Orbit, and the inverted Active Range requirement on the left.](images/remotetech-mun-relay.png)

### Related

[RemoteTech - Three-Satellite Network](Template-Walkthroughs#kerbin-commsat-network-contract-vessels-and-orbit-slots) (the RemoteTech twin of Kerbin CommSat Network)
