Objectives about **what a vessel is, carries or does**: parts, antennas, seats, type, staging, docking, recovery and destruction. **Category: Vessel.** Nodes marked *(CB)* are added by the Contract Builder.

Vessel actions (Spawn Vessel, Destroy Vessel, Change Vessel Ownership, Give Craft File) are on [Actions and Effects](Nodes-Actions-and-Effects).

| Node | In one line |
|---|---|
| [New Vessel](#new-vessel) *(CB)* | The vessel was launched after the contract was accepted |
| [Vessel Has Parts](#vessel-has-parts) *(CB)* | Has (or doesn't have) certain parts |
| [Vessel Has Antenna](#vessel-has-antenna) *(CB)* | Has a transmitting or relay antenna of some power (CommNet) |
| [Vessel Crew Capacity](#vessel-crew-capacity) *(CB)* | Has a number of seats |
| [Vessel Type](#vessel-type) *(CB)* | Is set to a type (station, relay, probe...) |
| [Vessel Mass](#vessel-mass) | Heavier or lighter than a mass |
| [Flight Conditions](Nodes-Location-and-Orbit#flight-conditions) *(CB)* | Altitude, speed, rate of climb, g-force and delta-v, all at once (described on Location and Orbit) |
| [Test Velocity](#test-velocity) | Faster or slower than a speed (older projects; use Flight Conditions) |
| [No Staging](#no-staging) *(CB)* | Must not stage |
| [Not That Vessel](#not-that-vessel) *(CB)* | Must not be a particular vessel |
| [Docking](#docking) *(CB)* | The vessel docks with another vessel |
| [Part Docking / Undocking](#part-docking--undocking) | Two docking ports are docked (older projects; use Docking) |
| [Part Test](#part-test) *(CB)* | Run a part's "Run Test" action |
| [Vessel Recovery](#vessel-recovery) | The vessel is recovered |
| [Vessel Destroyed (objective)](#vessel-destroyed-objective) *(CB)* | The vessel is destroyed, e.g. an impactor |
| [Vessel Lost (Fail)](#vessel-lost-fail) | Fail the contract if a vessel is destroyed |
| [Destroy Target](#destroy-target) *(CB)* | A vessel spawned by the contract is destroyed |

> **Vessel Destroyed or Vessel Lost (Fail)?** **Vessel Destroyed** is an **objective**: destroying the vessel is the task. **Vessel Lost (Fail)** is the Mission Builder's own "Vessel Destroyed" node, renamed in the Contract Builder: it only works as a **failure condition**.

---

## New Vessel

*(CB)* The vessel must have been **launched after the contract was accepted**. Stops players using a craft already in orbit.

**Example:** in an All Of (same vessel) "launch check" group, alongside the seats, parts and crew requirements, as in the *Mun Rescue Expedition* template.

---

## Vessel Has Parts

*(CB)* The vessel includes a number of parts matching a name, module, module type, category or manufacturer.

| Field | Notes |
|---|---|
| Check | **Part** (e.g. `mk1pod.v2`), **PartModule** (e.g. `ModuleDockingNode`), **PartModuleType** (e.g. `Antenna`), **Category** (e.g. `Science`), **Manufacturer** |
| Value | Comma-separate several |
| At least / At most (0 = no limit) | **At least 0 and at most 0 = must have none** |

**Examples:**

- "Two docking ports": PartModule `ModuleDockingNode`, at least 2.
- "Has a drill": PartModule `ModuleResourceHarvester`.
- "No parachutes": PartModule `ModuleParachute`, at least 0, at most 0.

**Tip:** part names are the *internal* names (`mk1pod.v2`, not "Mk1 Command Pod"). Module names are the most robust choice, because they also match modded parts.

---

## Vessel Has Antenna

*(CB)* The vessel has a **transmitting** or **relay** antenna with at least (and optionally at most) a given antenna power, using stock **CommNet**.

| Field | Notes |
|---|---|
| Antenna type | Transmit, Relay, Either |
| Minimum / Maximum antenna power (0 = no limit) | Antenna power as shown in the part info |

**Good to know:** with **RemoteTech** installed, Contract Configurator replaces this check with RemoteTech's. A contract using this node is exported to load **only in games without RemoteTech**. For RemoteTech games use [RemoteTech: Has Antenna](Nodes-RemoteTech#remotetech-has-antenna). A contract can't use both.

---

## Vessel Crew Capacity

*(CB)* The vessel has at least (and optionally at most) a number of **seats**.

**Example:** *Kerbin Station Core*: "Room for 6 Crew", minimum 6. *Mun Rescue Expedition*: at least 3 seats, so there's room for the rescued Kerbal.

### Related

[Vessel Has Astronauts](Nodes-Kerbals#vessel-has-astronauts) (who's actually aboard)

---

## Vessel Type

*(CB)* The vessel is set to a type in its rename dialog: Ship, Station, Base, Lander, Probe, Relay, Rover, Plane. **EVA** is a Kerbal on EVA (e.g. "Go on EVA" inside an All Of with the same vessel).

**Example:** "Set as a Relay" on each satellite of a network; "A Plane" for an aviation contract.

---

## Vessel Mass

*Stock.* Heavier or lighter than a mass (greater/less than only).

**Example:** "Lift a payload of at least 20 t" (combine with Reach Orbit in an All Of, same vessel).

---

## Test Velocity

*Stock.* Faster or slower than a speed, **surface** or **orbital** (greater/less than only). Velocity relative to a chosen body isn't supported.

**Older projects only:** the Contract Builder no longer offers this node in the sidebar ([Flight Conditions](Nodes-Location-and-Orbit#flight-conditions) does more). Projects and templates that already use it still open and export as before.

**Example:** *First Flight*-style aviation: "Flying above 200 m/s surface speed".

---

## No Staging

*(CB)* The vessel must **not stage**.

| Field | Default | Notes |
|---|---|---|
| Staging fails the contract | on | Off: only this objective becomes incomplete |

**Example:** "Single-stage to orbit": No Staging plus Reach Orbit in an All Of (same vessel), or No Staging left unconnected so it applies throughout.

---

## Not That Vessel

*(CB)* The vessel must **not** be the one picked under **Must not be**. For example, a "visiting ship" objective where the ship can't be the station itself.

**Good to know:** Contract Configurator logs a harmless "unexpected attribute 'vessel'" warning for this objective; the check works. Contract Vessels with *Different from the other contract vessels* on add these checks for you.

---

## Docking

*(CB)* The vessel **docks** with the vessel picked under **Docks with**. You pick vessels, not docking ports (any port will do), so Contract Vessels work as well as spawned vessels and your vessel. Both must be specific vessels.

| Field | Notes |
|---|---|
| Vessel | One of the two vessels |
| Docks with | The other vessel |

**Example:** "Dock the supply ship with Kerbin Station": Vessel = Contract vessel *Supply Ship*, Docks with = Contract vessel *Kerbin Station*.

**The docked vessel:** to make objectives about the vessel the two make once docked (e.g. "the station, now with its new module, reaches a higher orbit"), add a [Contract Vessel](Nodes-Contract-Setup#contract-vessel) with *Identified by* **Docking** and pick this objective as its *Docking objective*. Objectives after the docking can then pick it.

**Errors:** both sides are the same vessel; a vessel that isn't specific (e.g. Any/Active Vessel); the docked-vessel Contract Vessel is also one of the two vessels docking, or two Contract Vessels pick the same docking.

---

## Part Docking / Undocking

*Stock, older projects only.* Two docking **ports** (parts picked on the vessels' craft) are docked. The Contract Builder no longer offers it in the sidebar: it needs parts picked on a craft, so it can't be used with Contract Vessels. Use [Docking](#docking). Projects that already use it still open and export (docked only; undocking isn't supported).

---

## Part Test

*(CB)* Like the stock part test contracts: the player uses the part's **Run Test** action.

| Field | Notes |
|---|---|
| Part name | E.g. `solidBooster.sm.v2` |
| Celestial body | |
| Test conditions (shown to the player) | E.g. "Test while flying above 18 km" |

**The test conditions text is only shown to the player; it isn't checked.** To enforce conditions, add them as objectives before the Part Test, e.g. Reach Altitude 18 km → Part Test. The *Part Test - Flea* template is the simple version: just the part and a note saying "Run the test while landed on Kerbin".

### Related

[Experimental Part](Nodes-Actions-and-Effects#experimental-part), to lend the part if it isn't researched yet

---

## Vessel Recovery

*Stock.* The vessel is **recovered** at home.

**Example:** *Recover a Lost Probe*: Spawn Vessel (a probe core in orbit) docked at Start → Vessel Recovery of that spawned vessel.

---

## Vessel Destroyed (objective)

*(CB)* The vessel is destroyed, optionally by **hitting the ground** (an impactor mission).

| Field | Notes |
|---|---|
| Must hit the ground | On: it must impact terrain, not just break up |

**Example:** "Impact the Mun": SOI Reached (Mun) → Vessel Destroyed (must hit the ground).

## Vessel Lost (Fail)

*Stock* (the Mission Builder's *Vessel Destroyed* node, renamed). Only works as a **failure condition**: Start → Vessel Lost (Fail) (a specific vessel), marked as a **Fail** end node, means "fail the contract if this vessel is destroyed". Restricting it to a location isn't supported.

### Related

[Failure branches](Advanced-Failure-and-Timing#failure-branches)

---

## Destroy Target

*(CB)* A vessel **spawned by this contract** (picked under *Target vessel*) is destroyed. Use it for "clear the debris" or target-practice contracts.

**Example:** Spawn Vessel "Old Satellite" in orbit (docked at Start) → Destroy Target "Old Satellite".
