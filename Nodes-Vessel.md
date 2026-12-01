# Vessel Nodes

Objectives about **what a vessel is, carries or does**: parts, antennas, seats, type, staging, docking, recovery and
destruction. **Category: Vessel.** Nodes marked *(CB)* are added by the Contract Builder.

Vessel actions (Spawn Vessel, Destroy Vessel, Change Vessel Ownership, Give Craft File) are on
[Actions and Effects](Nodes-Actions-and-Effects).

| Node | In one line |
|---|---|
| [New Vessel](#new-vessel) *(CB)* | The vessel was launched after the contract was accepted |
| [Vessel Has Parts](#vessel-has-parts) *(CB)* | Has (or doesn't have) certain parts |
| [Vessel Has Antenna](#vessel-has-antenna) *(CB)* | Has a transmitting or relay antenna of some power (CommNet) |
| [Vessel Crew Capacity](#vessel-crew-capacity) *(CB)* | Has a number of seats |
| [Vessel Type](#vessel-type) *(CB)* | Is set to a type (station, relay, probe...) |
| [Vessel Mass](#vessel-mass) | Heavier or lighter than a mass |
| [Test Velocity](#test-velocity) | Faster or slower than a speed |
| [No Staging](#no-staging) *(CB)* | Must not stage |
| [Not That Vessel](#not-that-vessel) *(CB)* | Must not be a particular vessel |
| [Part Docking / Undocking](#part-docking--undocking) | Two vessels are docked |
| [Part Test](#part-test) *(CB)* | Run a part's "Run Test" action |
| [Vessel Recovery](#vessel-recovery) | The vessel is recovered |
| [Vessel Destroyed (objective)](#vessel-destroyed-objective) *(CB)* | The vessel is destroyed, e.g. an impactor |
| [Vessel Lost (Fail)](#vessel-lost-fail) | Fail the contract if a vessel is destroyed |
| [Destroy Target](#destroy-target) *(CB)* | A vessel spawned by the contract is destroyed |

> **Vessel Destroyed or Vessel Lost (Fail)?** **Vessel Destroyed** is an **objective**: destroying the vessel is the
> task. **Vessel Lost (Fail)** is the Mission Builder's own "Vessel Destroyed" node, renamed in the Contract Builder:
> it only works as a **failure condition**.

---

## New Vessel

*(CB)* The vessel must have been **launched after the contract was accepted**. Stops players using a craft already
in orbit.

**Example:** in an All Of (same vessel) "launch check" group, alongside the seats, parts and crew requirements, as in
the *Mun Rescue Expedition* template.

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

**Tip:** part names are the *internal* names (`mk1pod.v2`, not "Mk1 Command Pod"). Module names are the most robust
choice, because they also match modded parts.

---

## Vessel Has Antenna

*(CB)* The vessel has a **transmitting** or **relay** antenna with at least (and optionally at most) a given antenna
power, using stock **CommNet**.

| Field | Notes |
|---|---|
| Antenna type | Transmit, Relay, Either |
| Minimum / Maximum antenna power (0 = no limit) | Antenna power as shown in the part info |

**Good to know:** with **RemoteTech** installed, Contract Configurator replaces this check with RemoteTech's. A
contract using this node is exported to load **only in games without RemoteTech**. For RemoteTech games use
[RemoteTech: Has Antenna](Nodes-RemoteTech#remotetech-has-antenna). A contract can't use both.

---

## Vessel Crew Capacity

*(CB)* The vessel has at least (and optionally at most) a number of **seats**.

**Example:** *Kerbin Station Core*: "Room for 6 Crew", minimum 6. *Mun Rescue Expedition*: at least 3 seats, so
there's room for the rescued Kerbal.

**Related:** [Vessel Has Astronauts](Nodes-Kerbals#vessel-has-astronauts) (who's actually aboard)

---

## Vessel Type

*(CB)* The vessel is set to a type in its rename dialog: Ship, Station, Base, Lander, Probe, Relay, Rover, Plane.

**Example:** "Set as a Relay" on each satellite of a network; "A Plane" for an aviation contract.

---

## Vessel Mass

*Stock.* Heavier or lighter than a mass (greater/less than only).

**Example:** "Lift a payload of at least 20 t" (combine with Reach Orbit in an All Of, same vessel).

---

## Test Velocity

*Stock.* Faster or slower than a speed, **surface** or **orbital** (greater/less than only). Velocity relative to a
chosen body isn't supported.

**Example:** *First Flight*-style aviation: "Flying above 200 m/s surface speed".

---

## No Staging

*(CB)* The vessel must **not stage**.

| Field | Default | Notes |
|---|---|---|
| Staging fails the contract | on | Off: only this objective becomes incomplete |

**Example:** "Single-stage to orbit": No Staging plus Reach Orbit in an All Of (same vessel), or No Staging left
unconnected so it applies throughout.

---

## Not That Vessel

*(CB)* The vessel must **not** be the one picked under **Must not be**. For example, a "visiting ship" objective where
the ship can't be the station itself.

**Good to know:** Contract Configurator logs a harmless "unexpected attribute 'vessel'" warning for this objective;
the check works. Contract Vessels with *Different from the other contract vessels* on add these checks for you.

---

## Part Docking / Undocking

*Stock.* Two vessels are **docked**. Both must be specific vessels: Contract Vessels, spawned vessels, or the
player's vessel and one of those. Undocking isn't supported.

**Example:** "Dock the supply ship with Kerbin Station": docking between Contract vessel *Supply Ship* and Contract
vessel *Kerbin Station*.

**Errors:** docking two ports of the same vessel; a vessel that isn't specific (e.g. Any/Active Vessel on both sides).

---

## Part Test

*(CB)* Like the stock part test contracts: the player uses the part's **Run Test** action.

| Field | Notes |
|---|---|
| Part name | E.g. `solidBooster.sm.v2` |
| Celestial body | |
| Test conditions (shown to the player) | E.g. "Test while flying above 18 km" |

**The test conditions text is only shown to the player; it isn't checked.** To enforce conditions, add them as
objectives before the Part Test, e.g. Reach Altitude 18 km → Part Test. The *Part Test - Flea* template is the simple
version: just the part and a note saying "Run the test while landed on Kerbin".

**Related:** [Experimental Part](Nodes-Actions-and-Effects#experimental-part), to lend the part if it isn't researched yet

---

## Vessel Recovery

*Stock.* The vessel is **recovered** at home.

**Example:** *Recover a Lost Probe*: Spawn Vessel (a probe core in orbit) docked at Start → Vessel Recovery of
that spawned vessel.

---

## Vessel Destroyed (objective)

*(CB)* The vessel is destroyed, optionally by **hitting the ground** (an impactor mission).

| Field | Notes |
|---|---|
| Must hit the ground | On: it must impact terrain, not just break up |

**Example:** "Impact the Mun": SOI Reached (Mun) → Vessel Destroyed (must hit the ground).

## Vessel Lost (Fail)

*Stock* (the Mission Builder's *Vessel Destroyed* node, renamed). Only works as a **failure condition**:
Start → Vessel Lost (Fail) (a specific vessel), marked as a **Fail** end node, means "fail the contract if this
vessel is destroyed". Restricting it to a location isn't supported.

**Related:** [Failure branches](Advanced-Failure-and-Timing#failure-branches)

---

## Destroy Target

*(CB)* A vessel **spawned by this contract** (picked under *Target vessel*) is destroyed. Use it for "clear the
debris" or target-practice contracts.

**Example:** Spawn Vessel "Old Satellite" in orbit (docked at Start) → Destroy Target "Old Satellite".
