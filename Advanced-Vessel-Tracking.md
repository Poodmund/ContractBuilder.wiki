"Which vessel is this objective about?" is the question behind most surprising contract behaviour. This page explains how the Contract Builder answers it and the patterns that follow.

**Contents:**

- [The vessel picker](#the-vessel-picker)
- [Active Vessel: any craft, every time](#active-vessel-any-craft-every-time)
- [Same vessel for all](#same-vessel-for-all)
- [Contract Vessels](#contract-vessels)
- [Spawned and player-built vessels](#spawned-and-player-built-vessels)
- [Tests between two vessels](#tests-between-two-vessels)
- [Patterns](#patterns)
- [Pitfalls](#pitfalls)

---

## The vessel picker

Every objective about a vessel has a picker with these choices:

| Choice | In the exported contract |
|---|---|
| **Active Vessel** / **Any** (default) | No vessel tracking: whatever the player is flying when it's checked |
| **Contract vessel: *name*** | Tracked under that name. The first craft to complete an objective about it becomes *name* |
| A vessel from a **Spawn Vessel** node | That spawned vessel, by its name |
| A **player-built** Spawn Vessel | "Your vessel": the craft the contract tracks as the player's vessel |

Behind the scenes, Contract Configurator tracks vessels with *vessel parameter groups*: a group of objectives that must all be true for **one** vessel, which can **define** a name for that vessel or **refer** to a name defined earlier. The Contract Builder builds these groups for you from the picker choices and the logic groups.

---

## Active Vessel: any craft, every time

With **Active Vessel**, each objective is checked against whatever is being flown, independently:

```
Start ──► Orbit the Mun ──► Land on the Mun ──► Return Home        (all Active Vessel)
```

A player could orbit the Mun with probe A, land probe B, and bring capsule C home. That's often fine ("our program has done these things"), and it's how many stock contracts work. When it isn't, use one of the next two sections.

---

## Same vessel for all

The **All Of**, **Any Of** and **At Least N** groups have *Same vessel for all*, **on** by default. With it on, the whole group becomes one vessel group: every branch must be completed by the **same craft**.

```
Start ──► All Of (same vessel) ──┬─► New Vessel           ─┐
                                 ├─► Room for 5 Crew       ─┤
                                 ├─► Has a Docking Port    ─┼─► Message Inbox
                                 └─► Orbit the Mun         ─┘
```

This is the standard **"build a thing"** pattern (*Mun Orbital Station*, *Space Hotel*): one new vessel must meet every condition. Objectives inside the group should be left on **Active Vessel**; the group supplies the vessel.

**What the group tracks:**

- If the objectives in its branches all pick the **same Contract Vessel** (and nothing else), the group tracks that Contract Vessel. This is how each satellite's group works in *Kerbin CommSat Network*.
- Otherwise it tracks **"your vessel"**: the first such group in the contract defines it, and later ones refer to it. So **two same-vessel groups in one contract mean the same craft**: in *Mun Rescue Expedition*, the lander that passes "Launch a rescue lander" must also do "Work on the Mun". If the groups should be different craft, give each its own Contract Vessel.

**At Most N** is always about any vessel (it's a limit, not a task).

**Turn it off** when the branches are naturally different craft or don't involve a vessel: three SCANsat scans, science from several places, an outer group containing one group per satellite.

---

## Contract Vessels

A **Contract Vessel** node names a vessel, and that name appears in every picker. It's the most explicit and readable way to track vessels, and the only way to track **several** vessels in one contract.

**How it works:**

1. The first objective (or same-vessel group) about *CommSat I* that a craft completes **defines** *CommSat I* as that craft.
2. Every later objective about *CommSat I* must be done by that craft.
3. With *Different from the other contract vessels* on, the defining group also checks that the craft isn't already one of the contract's other Contract Vessels. One satellite can't be all three.

**Tying a chain to one craft:**

```
Contract Vessel: Flag Lander

Start ──► Land on the Mun ──► Plant Flag ──► Return Home     (each picks "Contract vessel: Flag Lander")
```

**Across contracts:** Contract Configurator remembers vessel names **between contracts**. A Contract Vessel set to *Identified by: An earlier contract* refers to a name another contract defined, and the contract is only offered while that vessel exists. See the Kerbin Station Core / Resupply [walkthrough](Template-Walkthroughs#kerbin-station-core-and-resupply-a-vessel-shared-between-contracts).

**The player's own vessels:** a [Vessel variable](Advanced-Variables-and-Expressions#vessel-variables) picks one of the player's existing vessels when the contract is offered (e.g. any station orbiting Kerbin); vessel pickers list it as *Variable: name*.

**After a docking:** two vessels that dock become one. A Contract Vessel set to *Identified by: Docking*, with a Docking objective picked, is the vessel they make, so objectives after the docking can be about the combined craft.

> **Screenshot Placeholder – `adv-vessel-picker.png`:** An objective's vessel picker open, showing Active Vessel, two spawned
> vessels and three "Contract vessel: ..." entries.

---

## Spawned and player-built vessels

**Spawn Vessel** puts a named vessel in the world. Objectives can pick it by name: *Recover a Lost Probe* recovers the spawned probe. Only spawned vessels can be used by **Destroy Vessel**, **Change Vessel Ownership** and **Destroy Target**.

A **player-built** Spawn Vessel (the Mission Builder's way of saying "the player will launch this") spawns nothing. It stands for **"your vessel"**: objectives that pick it are tied to the vessel the contract tracks as the player's, the same one a *Same vessel for all* group defines. If a test needs "your vessel" before anything has defined it, the export says *"This test needs your vessel, but no earlier objective identifies it"*.

For new contracts, **Contract Vessels are usually clearer** than player-built Spawn Vessels: you can have several, and their names show in the player's contract.

---

## Tests between two vessels

**Test Distance** (vessel to vessel), **Docking**, **RemoteTech: Connected to Vessel** and **Not That Vessel** involve two vessels. At least one side must be a **specific** vessel (a Contract Vessel, a spawned vessel, or "your vessel"); they can't both be "Active Vessel".

| From | To | Works? |
|---|---|---|
| Contract vessel *Supply Ship* | Contract vessel *Kerbin Station* | ✔ |
| Active Vessel | Spawned *Old Satellite* | ✔ (rendezvous with it in whatever you're flying) |
| Active Vessel | Active Vessel | ✘ |
| Contract vessel *A* | Contract vessel *A* | ✘ |

---

## Patterns

**"Build N separate things"** (satellite network, several landers): outer **All Of** with *Same vessel* **off** → one inner **All Of** (*same vessel* on) per thing → each inner group's objectives pick their own Contract Vessel. The *Kerbin CommSat Network* template is the model.

**"One craft does everything, in order":** a Contract Vessel, picked in every step.

**"One craft does everything, any order":** an All Of with *Same vessel for all*, objectives on Active Vessel.

**"Visit the station with a different ship":** Contract Vessels *Station* and *Visitor* (Different from the other contract vessels on), or **Not That Vessel** (must not be *Station*) in the visitor's group.

**"Follow-up contract about a vessel from before":** a Contract Vessel with the same name, *Identified by: An earlier contract*. Add **Requires: Contract** if it must also follow a particular contract.

**"Rescue or salvage":** Spawn Vessel (docked at Start) → objectives about the spawned vessel (Vessel Recovery, Test Distance, Docking).

---

## Pitfalls

- **A different vessel inside a same-vessel group.** An objective in a *Same vessel for all* group that picks some *other* vessel gets a warning: Contract Configurator may not track it as expected. Turn *Same vessel for all* off, or move that objective out of the group.
- **"Your vessel" first identified inside a branch.** If the player takes another branch of an Any Of, later objectives about "your vessel" may never be completable. The export notes this.
- **A Contract Vessel that's only ever the "other" vessel.** Docking, Test Distance and Connected to Vessel only check their *own* vessel; the other one must already be known. If nothing is ever about it (e.g. *Core docks with Module*, but no objective is about *Module*), the contract never learns which craft *Module* is and the test can't be completed. The export stops with an error: add an objective about it first, such as New Vessel → Reach Orbit with *Module* picked.
- **Vessel names are global.** Two contracts (or two contract packs) using a Contract Vessel called *Station* refer to the same name. Use distinctive names.
- **Docking merges vessels.** When two craft dock, KSP turns them into one vessel. Complete objectives about the separate craft (e.g. "Carry 200 Monopropellant" on the supply ship) **before** the docking step.
- **Separation.** If an objective refers to a part of a vessel that later separates (a lander from its mothership), the contract tracks the whole original vessel; the export notes this.

### Related

[Contract Vessel](Nodes-Contract-Setup#contract-vessel) · [Core Concepts](Core-Concepts#which-vessel-is-an-objective-about) · [Logic groups](Nodes-Logic-and-Flow#the-logic-groups)
