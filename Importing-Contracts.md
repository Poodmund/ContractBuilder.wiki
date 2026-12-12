**Import** turns an existing Contract Configurator contract into a Contract Builder project: one of your own exports, or a contract from a contract pack you have installed. Use it to learn how a contract is built, to make your own version of one, or to bring a hand-written contract into the editor.

**Contents:**

- [Importing a contract](#importing-a-contract)
- [What becomes nodes](#what-becomes-nodes)
- [What's kept as config](#whats-kept-as-config)
- [How the objectives are laid out](#how-the-objectives-are-laid-out)
- [After importing](#after-importing)
- [Custom Objective and Custom Config](#custom-objective-and-custom-config)

---

## Importing a contract

1. In the Contract Builder, press **Import Contract**, the button with the folder icon to the left of **Export Contract**.
2. Pick a contract.
   - The list shows **every contract type KSP loaded**, grouped by contract group: your Contract Builder exports and every installed contract pack. Type in **Search** to narrow it down.
   - Or type the path of a **.cfg file** (full, or relative to the KSP folder, e.g. `GameData/MyPack/Contracts/Orbit.cfg`) and press **Read** to list the contract types in that file. **Loaded** goes back to the full list.
3. The contract becomes a **new project** under **My Contracts**, named after the contract's title. A summary lists what became nodes and what was kept as config.
4. Press **Open it now**, or open it later from **Load**. If the contract open in the editor has unsaved changes, save it first.

> **Screenshot Placeholder – `import-window.png`:** The Import a Contract window: the search box, the list of contract types grouped by contract group, and the .cfg file field.

---

## What becomes nodes

| In the contract | Becomes |
|---|---|
| Name, title, description, synopsis, completed message, notes, agent, target body, rewards and penalties, prestige, expiry, deadline, repeat limits, declinable/cancellable | **Contract Settings**. The contract keeps its name (exported as `CB_name`), and a requirement on the contract itself (e.g. a cooldown) refers to `CB_name`. A target body that's an expression (e.g. `HomeWorld()`) becomes a hidden Body variable that Contract Settings picks |
| `DATA` | A **Contract Variable** per value (Value: Expression), with its repeat-values setting, requirement text and `requiredValue` (*Must have a value*). CelestialBody, Biome, int, double, float, string, Kerbal and Vessel get their own type; others (`List<CelestialBody>`, `List<string>`, `ScienceSubject`, `Duration`, `bool`, `long`...) are type **Other**, with the type as it is (so a `long` stays a whole number) |
| `DATA_EXPAND` with a list of plain values, e.g. `[0, 1, 2]` | A **Contract Variable** set to *One contract each* |
| `REQUIREMENT` of a type with a Requires node (Tech Researched, Part Unlocked, Complete/Accept Contract, body milestones, Reputation, Funds, Science, Facility, HasAstronaut, Expansion, Can Research, career records, Orbital Survey, Valid Vessel, Expression) | That **Requires:** node, with its title, "invert" and "check while active" settings. A body milestone with no `targetBody` uses the contract's target body |
| `REQUIREMENT` `All`, `Any`, `AtLeast`, `AtMost` with requirements inside | A **Requirement Group**, its requirements set to *Part of group* |
| `PARAMETER` `ReachState` | **Reach Orbit** (only a body and an orbiting situation) or **Flight Conditions**. `situation = LANDED` plus `situation = SPLASHED` becomes *Landed or splashed*; no `speedMode` becomes *Automatic* (surface speed while landed, splashed or flying, orbital speed otherwise) |
| `Orbit`, `CollectScience`, `HasCrew`, `HasCrewCapacity`, `HasResource`, `HasResourceCapacity`, `HasAntenna`, `VesselIsType`, `PartValidation`, `ReachSpace`, `ReturnHome`, `NewVessel`, `VesselDestroyed`, `IsNotVessel`, `Docking`, `Rendezvous` | **Reach Orbit**, **Collect Science**, **Vessel Has Astronauts**, **Vessel Crew Capacity**, **Vessel Has Resource**, **Vessel Has Antenna**, **Vessel Type**, **Vessel Has Parts**, **Reach Space**, **Return Home**, **New Vessel**, **Vessel Destroyed**, **Not That Vessel**, **Docking**, **Distance** (stock) |
| `Duration` | **Time Since Node** (stock), its time in days or years kept as written in Objective Options' *Timer: duration* (so it follows the game's calendar), counting from acceptance (nothing before it), from the objective its `parameter` names, or from the objective just before it when that one stays complete once complete. A Duration that must restart whenever something before it stops being true (e.g. "stay stopped on the runway for 10 s") is kept as a Custom Objective, which does exactly that |
| `ITERATOR` inside an objective or a group | A **Repeat for Each** node docked onto its node, with the list as an expression (Bodies, Biomes, ScienceSubjects, Kerbals, Vessels, Numbers or Situations, from the ITERATOR's type) and its name. References to the item from objectives further in (`@../idx`) are written `@idx`; the export puts the `../` back. A setting that's just the item, when nothing else uses the item (e.g. `targetBody = @targetLanding`), names the repeat instead (`targetBody`), so the repeat sets it and the node doesn't have to hold `@targetLanding`. (When something else uses it, e.g. `maxAltitude = @targetFlyby.SpaceAltitudeThreshold()`, the name stays: there, `@targetBody` would be the objective's own `targetBody` setting, which Contract Configurator keeps as a list.) A repeated group stays a group (an All Of, Any Of...), even with one objective. If the parameter can't become a node of its own (it's part of another objective's node, or of a group kept as config), that ITERATOR stays in it, as config |
| `HasPassengers` with the contract's `SpawnPassengers` | **Carry Passengers**, holding the passengers: a number (or an expression, e.g. `@/touristCount`), or the Kerbals `kerbal` names (a variable as it is; an expression such as `NewKerbal(Male, "Tito Kerman")` becomes a Kerbal variable). A `RecoverKerbal` without Kerbals of its own (or the same ones) becomes **Recover Passengers** for them. HasPassengers and RecoverKerbal without Kerbals of their own mean every Kerbal the contract spawns, so this needs one `SpawnPassengers`, no `SpawnKerbal` or `SpawnVessel`, and one `HasPassengers`; otherwise (and if the HasPassengers stays as config) the passengers stay as config. Passengers Contract Configurator generates from a number are always tourists, whatever `kerbalType` says, so they're imported as tourists |
| `ReachSpecificOrbit` with its orbit in an `OrbitGenerator` | **Reach Generated Orbit**, holding the orbit: a `RANDOM_ORBIT`'s type and settings, or a `FIXED_ORBIT`'s orbit expression (e.g. `CreateOrbit(...)`, `@/groupSat.Orbit()`) as orbit type *EXPRESSION*. An orbit without its own `targetBody` uses the contract's target body. The orbits and the objectives that reach them are linked by number, so it's all of them or none: if one `ReachSpecificOrbit` stays as config (or an orbit is an `ORBIT` block of numbers, or isn't reached by exactly one objective), the `OrbitGenerator` and every `ReachSpecificOrbit` stay as config |
| `SpawnVessel` behaviours | A stock **Spawn Vessel** node per `VESSEL`, docked onto Start and left Player Built (so no craft is needed in the project), with a **Spawn Options** node holding its name (an expression too, e.g. `@/markers.ElementAt(0)`), part (`craftPart`) or other mod's craft file (`craftURL`), owner (no `owned` means not the player's, as in Contract Configurator), type and flag. A landed vessel's spot or known place goes on the nodes. What the nodes can't hold goes into Spawn Options' *Contract Configurator values*: an orbit block of numbers stays on the Spawn Vessel node, but an orbit block of expressions becomes `ORBIT.SMA = ...`, `ORBIT.ECC = ...` lines (one per value, written back into the block), an `ORBIT = <expression>` stays as it is, and `targetBody` (`@/targetBody` when there's none) since it decides the body. Objectives about the vessel (`vessel = <its name>`) pick the Spawn Vessel node. A `SpawnVessel` stays as config if it has crew (`CREW`), spawns after an objective, or expressions use it by name |
| The chain's last step (the last objective with `completeInSequence`) when it's only `VesselNotDestroyed` and `KerbalDeaths` (alone, or in an `All`, e.g. "safely") | A **failure branch** from Start per rule: **Vessel Lost (Fail)** for its vessel, or **Kerbal Killed**, each a Fail end, with a docked Objective Options for its title and what Kerbal Killed has no field for (`vessel`, `kerbal`, `countMax`). Such rules are met from acceptance and fail the contract if broken before the end, which is what failure branches do; the group itself (and its title) goes. Objectives after the chain (e.g. "and recover") stay; the rules are then watched until they're done too, a little longer than in the original (noted) |
| `WaypointGenerator` behaviours | A **Waypoint** node per waypoint (`WAYPOINT` → Fixed, `PQS_CITY` → KnownPlace with its offset, `RANDOM_WAYPOINT` → Random, `RANDOM_WAYPOINT_NEAR` → RandomNear with the waypoint it's near), made in the original order so each keeps its number; one with `count = 3` becomes three nodes, which is what Contract Configurator makes of it. Expressions (latitude, altitude such as `Random(1000, 5000)`, a body like `@/base.CelestialBody()`) are kept as they are; an icon that's another mod's texture goes into *Icon file*; `hidden = true` becomes *Never*, an expression *Expression*, and `parameter` *AfterObjective* with that objective picked. When an expression uses the WaypointGenerator by name (`@/Sites.Waypoints()`), the name becomes the *Waypoint list name*. It's all of them or none: if a waypoint has something a Specify Waypoint node can't hold (`chained`, `clustered`, a `vessel` to be near, a count that's an expression...), is shown after an objective that stays as config, or the contract has several WaypointGenerators and expressions use one by name, every waypoint stays as config, and so do the `VisitWaypoint`s |
| `VisitWaypoint` | **Visit Waypoint**, picking the Specify Waypoint node its `index` numbers (an expression index, e.g. `@/selectedWaypoint`, is kept as the waypoint number), with its distances, messages and *Hide the waypoint once reached* |
| `Expression` behaviours that change numbers kept between contracts (`TouristCount = TouristCount + @Tourism:touristCount`, `$x - 1`, `x = 5`) | A **Change Counter** node per value (Add, Subtract or Set, the amount as written), docked onto Start (`CONTRACT_ACCEPTED`, or `CONTRACT_OFFERED` with *When* ContractOffered), the objective (`PARAMETER_COMPLETED`) or the End node (`CONTRACT_COMPLETED_SUCCESS`). One that stores true/false, a list or another type, or changes on failure, keeps the whole behaviour as config |
| `KSCConnectivity`, `VesselConnectivity` (RemoteTech) | **RemoteTech: Connected to KSC**, **RemoteTech: Connected to Vessel** |
| A `VesselParameterGroup` with one objective inside | That node, for the group's vessel |
| A `VesselParameterGroup` with several objectives | An **All Of** node with *Same vessel for all* on, the objectives as its branches. When a contract has several such groups without `define` or `vessel`, each gets a Contract Vessel of its own (Vessel1, Vessel2...; they may be the same craft), so they don't all have to be one vessel |
| `define = X` / `vessel = X` | A **Contract Vessel** called X. `vessel = @/name` of a Vessel variable picks that variable; a name held in a text variable (`define = @/craft`) becomes a Contract Vessel called `@/craft`, which Contract Configurator fills in |
| `All`, `Any`, `AtLeast`, `AtMost`, `None` | **All Of**, **Any Of**, **At Least N**, **At Most N**, **None Of**, the objectives inside as branches |
| `Sequence`, and objectives with `completeInSequence` | A chain of objectives, in order. Several objectives before the first one with `completeInSequence` can be done in any order, so they start the chain as an **All Of**. The export locks a passed step (it stays done); a step Contract Configurator keeps checking in the original (most vessel objectives, e.g. "at the waypoint" before "land") gets Objective Options' **Keep Updating**, so it must still be true when the next step is done. In an `Any`, `AtLeast` or `AtMost`, `completeInSequence` isn't a chain, so such a group is kept as config |
| `Not` around one objective | That objective with Objective Options' **Must NOT be true** |
| An objective's (or group's) title, rewards, notes, completed message, optional, hidden, hideChildren, disableOnStateChange | A docked **Objective Options** node (also on logic groups) |
| `DialogBox` behaviour | A **Dialog Box** node per box, docked onto Start (`CONTRACT_ACCEPTED`), the objective it waits for (`PARAMETER_COMPLETED`), or the End node (`CONTRACT_SUCCESS`) |
| `DestroyVessel`, `ChangeVesselOwnership` behaviours | A **Destroy Vessel** / **Change Vessel Ownership** node per vessel, docked onto Start (`CONTRACT_ACCEPTED`), each objective it waits for (`PARAMETER_COMPLETED`), or End (`CONTRACT_SUCCESS`; `CONTRACT_COMPLETED` with *Whenever the contract ends* on). The vessel becomes a Contract Vessel, or the Vessel variable it names |
| `ChangeKerbalType` behaviour | A **Change Kerbal Type** node for each new type and trait, docked the same way. Kept as config if a Kerbal's `KERBAL_INFO` has no `kerbalType` (the node always sets one) |
| `RemoveKerbal` behaviour | A **Remove Kerbal** node on End (it removes them when the contract ends either way) |
| `AwardExperience` behaviour | An **Award Experience** node: on End for named Kerbals, or docked onto each objective whose vessel's crew get it. Kept as config when the experience is an expression |
| `ExperimentalPart` behaviour | An **Experimental Part** node docked where the parts are lent (Start, an objective, or End), taken back when the contract ends or never |
| `Message` behaviour | A **Message Inbox** node per `CONDITION`, docked where it happens |

### Values from the contract group

A pack's contracts often use values from their contract group's `DATA`, written `@Group:name` (e.g. `@Tourism:touristCount`). Those only work while the contract is in that group, and the export goes into the Contract Builder's group. So the group values the contract uses, and the ones they use in turn, are copied into the project as the contract's own variables (or Custom Config `DATA`), and the references point at them: the export doesn't need the pack. Contract Configurator works group values out for each contract anyway, so they behave the same. A copied value that has the same name as one of the contract's own gets the group's name in front (e.g. `Tourism_touristCount`). The group's agent is used if the contract has none of its own.

### Expressions and settings a node has no field for

Contract packs often use expressions where a node takes a number, e.g. `minPeA = @/targetBody.AtmosphereAltitude() + 5000` or `minCrew = Random(1, 4)`. Those still become the node: the field keeps its default, and the setting goes into the docked Objective Options node's **Contract Configurator values** box, which sets it on the exported parameter instead. A vessel group's `duration` and `defineList` (the list of vessels other contracts pick from, e.g. `$SatList`) go there too, as `VesselParameterGroup.duration = 2d`; such a group becomes an **All Of** (same vessel) even with one objective, so the export has a vessel group to set them on. See [Contract Setup: Objective Options](Nodes-Logic-and-Flow#objective-options).

A block that a node still can't hold (an unknown setting, requirements or an iterator inside an objective...) is kept as config, so the contract behaves as before. So is a deadline or expiry that's an expression (e.g. `deadline = @STGUnmannedMissions:travelTime * 10`): it goes into the Custom Config node, and Contract Settings leaves its own empty.

A contract with no description keeps none, so Contract Configurator still writes one from its topic and subject. A list setting (a key given more than once) becomes a node only where the node takes a list (parts, Kerbals, vessels...); otherwise the objective is kept as config.

## What's kept as config

Everything else is kept exactly as it was:

- **Objectives** without a node (other types, other mods' parameters, objectives with `REQUIREMENT` inside, `VisitWaypoint` with waypoints kept as config, `RecoverKerbal` and `HasPassengers` other than the above, `KerbalDeaths` and `VesselNotDestroyed` elsewhere...) become **Custom Objective** nodes, in their place in the flow. Inside a group, only that one objective is kept; the rest of the group still becomes nodes.
- **Behaviours** other than the above (`SpawnKerbal`, `SpawnPassengers` that isn't a Carry Passengers node...), dialog boxes aside, other `DATA`, nested requirements with something no node holds, and other contract settings go into one **Custom Config** node.

On export, both write their config back unchanged. You can edit them, or rebuild them with Contract Builder nodes as you go.

## How the objectives are laid out

A contract's objectives are all needed, in any order, except that one with `completeInSequence` waits for the ones before it. So the objectives up to the last one in sequence become the path from **Start** to the **End**; the rest are **unconnected objectives**, done whenever, as in the original. If one of those is a group (several nodes), the path and the groups become branches of an **All Of**.

Groups lay out left to right: a logic group node, its branches stacked to its right, and the node they rejoin at after them. A path that would end on a logic group ends on a **Done** node (Always True) instead, because a group's branches need a node to rejoin at. For the same reason a group with only one branch gets a second, empty one, an Always True node called *(no other branch)*: the export finds where the branches rejoin from where they meet. Rearrange anything freely.

## After importing

- **Group:** a contract from a pack was in that pack's contract group. The project exports into the Contract Builder's group instead, because a group with the same name as the pack's would clash with it (the group values it used are copied in, see above). Add a **Contract Group** node to put it in a group of your own. A contract the Contract Builder exported keeps its group. The group's own limits (e.g. its `maxSimultaneous`) don't come with it.
- **A vessel the contract spawns itself** (a `SpawnVessel` kept in Custom Config) that an objective or action names becomes a Contract Vessel "from an earlier contract". The export sees the SpawnVessel, so it doesn't add the usual "must already exist" requirement.
- **`NEEDS[...]` blocks:** the list shows contracts as KSP loaded them, after Module Manager, so a block for a mod you don't have installed (e.g. `REQUIREMENT:NEEDS[Kopernicus]`) is already gone and isn't in the project.
- **Two copies:** the export is a new contract (`CB_<project name>`). The original is still installed, so both are offered. Uninstall the pack, or change one of them, if that isn't what you want.
- **Check the export report:** export the project once and read the report. Custom config isn't checked by the Contract Builder, but Contract Configurator checks it when it loads, so watch **Alt+F10** for errors.
- **Layout:** setup nodes (variables, requirements, Contract Vessels, Custom Config) are stacked to the left and below the Start node; move them wherever you like.
- **Contract Configurator values:** an objective whose Objective Options has values in this box is exported with them. Open it to see what the node's own fields don't show.

---

## Custom Objective and Custom Config

These two nodes can also be placed by hand, for anything the Contract Builder has no node for.

**Custom Objective** (Utility): one Contract Configurator `PARAMETER` block, typed in, placed in the flow like any objective. Leave **Vessel** on *Any* to export the block as it is; pick a vessel to put it in a vessel group for that vessel. See [Logic and Flow: Custom Objective](Nodes-Logic-and-Flow#custom-objective).

**Custom Config** (Contract): `BEHAVIOUR`, `REQUIREMENT`, `DATA`, `DATA_EXPAND` and `PARAMETER` blocks and contract values (`key = value`), added to the contract unchanged. See [Contract Setup: Custom Config](Nodes-Contract-Setup#custom-config).

### Related

[Sharing Contracts](Sharing-Contracts) · [Under the Hood](Advanced-Under-the-Hood) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
