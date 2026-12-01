# Action and Effect Nodes

Nodes that **make something happen** rather than wait for the player: spawn a vessel or Kerbal, show a message, pay
funds, unlock parts, change a counter. They're spread over several sidebar categories (Spawnable, Utility, Currency
and Score, Kerbal, Vessel, Resources and Science); this page collects them all. Nodes marked *(CB)* are added by the
Contract Builder.

| Node | Category | In one line |
|---|---|---|
| [Spawn Vessel](#spawn-vessel) | Spawnable | Put a vessel in the world (landed or in orbit) |
| [Spawn Kerbal](#spawn-kerbal) | Spawnable | Put a Kerbal in the world, e.g. stranded for a rescue |
| [Dialog Message](#dialog-message) | Utility | A pop-up window with a heading and a portrait |
| [Display Message](#display-message) | Utility | A plain pop-up window |
| [Message Inbox](#message-inbox) *(CB)* | Utility | A message in the player's inbox |
| [Play Cut Scene](#play-cut-scene) *(CB)* | Utility | Play a Contract Configurator cut scene |
| [Change Counter](#change-counter) *(CB)* | Utility | Add to, subtract from or set a counter shared by all contracts |
| [Change Funds](#change-funds) | Currency and Score | Pay (or take) funds |
| [Award Experience](#award-experience) *(CB)* | Kerbal | Give Kerbals experience |
| [Change Kerbal Type](#change-kerbal-type) *(CB)* | Kerbal | Turn a tourist into crew, crew into an applicant... |
| [Remove Kerbal](#remove-kerbal) *(CB)* | Kerbal | Remove Kerbals from the game when the contract ends |
| [Destroy Vessel](#destroy-vessel) *(CB)* | Vessel | Remove a vessel the contract spawned |
| [Change Vessel Ownership](#change-vessel-ownership) *(CB)* | Vessel | Give a spawned vessel to the player, or take it away |
| [Give Craft File](#give-craft-file) *(CB)* | Vessel | Copy a .craft file into the player's VAB or SPH |
| [Unlock Part](#unlock-part) *(CB)* | Resources and Science | Give parts when the contract is completed |
| [Unlock Tech](#unlock-tech) *(CB)* | Resources and Science | Research tech nodes when the contract is completed |
| [Experimental Part](#experimental-part) *(CB)* | Resources and Science | Lend an unresearched part |

---

## When does an action happen?

**Where you put an action decides when it happens**: this is the same for every node on this page.

| Placed... | Happens... |
|---|---|
| Docked to the **Start** node, or right after Start | When the contract is **accepted** |
| After an objective (connected from it, or docked onto it) | When **that objective is completed** |
| On an **End** node marked Success (or after the last objective) | When the contract **succeeds** |
| On an **End** node marked **Fail**, or on a Fail branch | When the contract **fails** |

Docking keeps the graph tidy: several actions can be stacked under Start or under an objective. Actions can't be
docked onto other actions, requirements or logic groups.

Some effects can only happen at certain moments (Unlock Part only at completion, Spawn Kerbal only at acceptance...).
The export report says when an action was moved or left out. See
[Core Concepts: actions](Core-Concepts#when-actions-happen).

> 📷 **Screenshot – `actions-placement.png`:** A small graph showing the three placements: a Dialog Message docked to
> Start, a Message Inbox after an objective, and a Change Funds on the Success end node, each with a label.

**The editor's own "Show Screen Message" node isn't available** in the Contract Builder.

---

## Spawn Vessel

*Stock.* Puts a vessel in the world: **landed** or **splashed** at a spot, or **in orbit**. Use it for rescue,
repair, salvage and "visit this station" contracts.

| Setting | Notes |
|---|---|
| Vessel | A craft from the editor's craft list (saved into the contract's folder) |
| Situation | Landed / splashed (a spot picked on the map) or orbiting (an orbit shaped in the map) |
| Crew | Seats can be filled with **Contract Kerbals** |
| Player-built | When the vessel is one the **player** builds and launches, nothing is spawned |

**When:** at acceptance (docked to Start, or connected straight after it) or after an objective. Spawning when the
contract ends has no effect and is left out.

**With variables:** for a landed vessel, dock **Use Variables** with Latitude/Longitude Number variables to spawn it
at a random spot each offer. Use Variables can't dock onto a node that is itself docked, so connect the Spawn Vessel
after Start with an arrow rather than docking it to Start.

**Example:** *Recover a Lost Probe*: Spawn Vessel (a probe in orbit) docked at Start → Vessel Recovery (that vessel).

> 📷 **Screenshot – `node-spawn-vessel.png`:** The Spawn Vessel pane with a craft selected and the orbit editor open in
> the map view.

**Good to know:**

- The spawned vessel then appears in every objective's **vessel picker** under its name.
- The craft file is copied into the exported contract's `Ships\` folder, so sharing the contract folder brings it.
- **Not supported:** spawning on the launch pad or runway.
- A **player-built vessel** (one the player launches) works like a [Contract Vessel](Nodes-Contract-Setup#contract-vessel):
  objectives can be about it, and nothing is spawned.
- Related actions: [Destroy Vessel](#destroy-vessel), [Change Vessel Ownership](#change-vessel-ownership),
  [Destroy Target](Nodes-Vessel#destroy-target) (objective).

---

## Spawn Kerbal

*Stock.* Puts a Kerbal in the world, **landed** at a spot or **in orbit**.

| Setting | Notes |
|---|---|
| Kerbal | From the **Contract Kerbals** roster on the Start node |
| Location | Landed (a spot on a body) or orbit |
| **Stranded** | On: the Kerbal is **not** the player's until picked up, and **joins the crew once recovered**, like the stock rescue contracts. Off: the player owns them straight away |

**When:** only at acceptance: docked to Start, or connected straight after it. Spawning part-way through is an error.

**Example:** *Rescue from Kerbin Orbit*: Spawn Kerbal "Lodrin Kerman", Stranded, in a 120 km orbit → Kerbal Recovery
"Lodrin Kerman".

**With variables:** for a landed Kerbal, dock **Use Variables** with Latitude/Longitude Number variables to put them
at a random spot each offer. Connect the Spawn Kerbal straight after Start with an arrow (Use Variables can't dock
onto a node that is itself docked to Start). The *Mun Rescue Expedition* template does this. See
[Use Variables](Nodes-Contract-Setup#use-variables).

**Related:** [Kerbal Recovery](Nodes-Kerbals#kerbal-recovery), [Kerbal Killed](Nodes-Kerbals#kerbal-killed)
(failure), [Remove Kerbal](#remove-kerbal)

---

## Dialog Message

*Stock.* A pop-up window with a **heading**, the text, and optionally an **instructor portrait** (Gene, Wernher...).

**Example:** docked to Start: heading "Welcome aboard", Gene Kerman: "We've lost contact with Jedmund on the Mun..."

**Good to know:** exported as a Contract Configurator dialog box. A message on the **Success** end is also used as the
contract's completion text if Contract Settings doesn't set one.

## Display Message

*Stock.* Like Dialog Message, without a heading or portrait.

> 📷 **Screenshot – `dialog-in-game.png`:** An exported Dialog Message appearing in flight, with the instructor's
> portrait.

---

## Message Inbox

*(CB)* A message in the player's **inbox** (the envelope icon), with a subject and text. Quieter than a pop-up, and
the player can read it later.

| Field | Notes |
|---|---|
| Subject | Empty: "Message" |
| Message | Required |

**Example:** *Space Hotel*: after the hotel is built, "Hotel open: The first guests are booked. Good work on the
hotel!"

---

## Play Cut Scene

*(CB)* Plays a **Contract Configurator cut scene** (camera moves, Kerbal dialogue) from a definition file.

| Field | Notes |
|---|---|
| Cut scene file | Path inside GameData to a CC cut scene `.cfg` |

**Good to know:** writing cut scene definitions is outside the Contract Builder; see Contract Configurator's
documentation. The file must ship with your contract (put it in the contract's folder, or your own mod folder).

---

## Change Counter

*(CB)* Adds to, subtracts from, or sets a **counter** that every contract can see: "stations built", "satellites in
the weather network". Counters start at 0 and are saved with the game.

| Field | Default | Notes |
|---|---|---|
| Counter name | `stationsBuilt` | Letters, digits and `_`, starting with a letter |
| Change | Add | **Add**, **Subtract**, **Set** |
| Amount | 1 | |

**Example:** *Weather Satellite* adds 1 to `weatherSatellites` once the satellite is in orbit; *Weather Network Bonus*
has **Requires: Counter** `weatherSatellites` at least 3. See the
[walkthrough](Template-Walkthroughs#weather-satellite-and-weather-network-bonus-counters).

**Good to know:**

- Counters are shared by **every** contract in the game, including other people's. Use a distinctive name
  (e.g. `myCustomCounterWeatherSatellites`) for contracts you share.
- In texts and expressions, a counter is `$name`.

**Related:** [Requires: Counter](Nodes-Requirements#requires-counter),
[Requires: Expression](Nodes-Requirements#requires-expression),
[Advanced: Variables and Expressions](Advanced-Variables-and-Expressions)

---

## Change Funds

*Stock.* Pays (**add**) or takes (**subtract**) funds.

| Placed... | Add | Subtract |
|---|---|---|
| At acceptance | Added to the **advance** | Left out (warning) |
| After an objective | That objective's **reward** | Left out (warning): objectives can only pay |
| On Success | Added to the **completion reward** | Reduces the completion reward |
| On Fail | Left out (warning) | Added to the **failure penalty** |

**Tip:** for most contracts it's simpler to set the rewards in **Contract Settings** and per-objective rewards in
**Objective Options**. Change Funds is handy when a *branch* should pay differently (e.g. two End nodes with different
payouts). Changing science or reputation isn't supported; use Contract Settings and Objective Options for those.

---

## Award Experience

*(CB)* Gives Kerbals **experience points**.

| Field | Default | Notes |
|---|---|---|
| Experience points | 1 | At least 1 |
| Kerbal name(s) (optional) | | Empty: the crew of the vessel that completed the objective **before** this node |
| Award immediately | off | Off: awarded when the contract is completed |

**Example:** after "Land on Duna": Award Experience 2 (empty names), so whoever landed gets it.

**Errors:** no names and not after an objective; on a failure path.

---

## Change Kerbal Type

*(CB)* Changes Kerbals' **type** (Crew, Tourist, Applicant, Unowned) and optionally their **trait**.

**Example:** a rescued tourist is so impressed they sign up: after Kerbal Recovery "Bill Smith Kerman" → Change Kerbal
Type, Crew, Engineer.

---

## Remove Kerbal

*(CB)* Removes named Kerbals from the game **when the contract ends**, wherever you place the node. For Kerbals that
only existed for this contract.

---

## Destroy Vessel

*(CB)* Removes a vessel **this contract spawned** (picked from the spawned vessels). E.g. remove a "decoy" at the end
of a test.

## Change Vessel Ownership

*(CB)* Gives a vessel **this contract spawned** to the player (**Player owns it** on), or makes it unowned (off).

**Example:** the contract spawns a lander for the player to use; if the contract fails it's taken back: Fail end node
→ Change Vessel Ownership (off). Vessels spawned by Spawn Vessel start out owned by the player.

**Errors (both):** a vessel the contract doesn't spawn (Active Vessel, a Contract Vessel).

---

## Give Craft File

*(CB)* Copies a `.craft` file from GameData into the player's **VAB**, **SPH** or **subassemblies**, so they can launch
it.

| Field | Notes |
|---|---|
| Craft file | Path inside GameData, e.g. `MyMod/Ships/Probe.craft` |
| Copy to | VAB, SPH, SubAssembly |

**Good to know:** the file must be shipped with the contract (in your own mod folder). The path must end in `.craft`.

---

## Unlock Part

*(CB)* Gives parts **when the contract is completed** (wherever it's placed; the report notes this).

| Field | Default | Notes |
|---|---|---|
| Part name(s) | | Internal names, comma-separated, e.g. `mk1pod.v2` |
| Also research its tech | on | |

## Unlock Tech

*(CB)* Researches tech tree nodes for free **when the contract is completed**. Tech node IDs, e.g. `advRocketry`,
`survivability`.

## Experimental Part

*(CB)* **Lends** parts the player hasn't researched yet, from the point where the node is placed.

| Field | Default | Notes |
|---|---|---|
| Part name(s) | | |
| Taken back | ContractEnds | **ContractEnds** or **Never** (they keep it) |

**Example:** the classic "test this new engine": Experimental Part docked to Start (lend the engine) → Part Test.

**Errors:** on a failure path. Given at completion and taken back at completion: kept instead (warning).
