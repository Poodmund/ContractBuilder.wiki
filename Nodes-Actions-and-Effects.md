Nodes that **make something happen** rather than wait for the player: spawn a vessel or Kerbal, show a message, pay funds, unlock parts, change a counter. They're spread over several sidebar categories (Spawnable, Utility, Currency and Score, Kerbal, Vessel, Resources and Science); this page collects them all. Nodes marked *(CB)* are added by the Contract Builder.

| Node | Category | In one line |
|---|---|---|
| [Spawn Vessel](#spawn-vessel) | Spawnable | Put a vessel in the world (landed or in orbit) |
| [Spawn Kerbal](#spawn-kerbal) | Spawnable | Put a Kerbal in the world, e.g. stranded for a rescue |
| [Spawn Options](#spawn-options) *(CB)* | Spawnable | More settings for a Spawn Vessel or Spawn Kerbal: derelicts, single parts, random crew, known places, orientation |
| [Dialog Message](#dialog-message) | Utility | A pop-up window with a heading and a portrait |
| [Display Message](#display-message) | Utility | A plain pop-up window |
| [Dialog Box](#dialog-box) *(CB)* | Utility | A pop-up with a title, a picture (instructor, Kerbal or image), colours, position and size |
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
| On a **Fail branch** (after its objective, on the way to the Fail end) | When **that** failure happens (e.g. only when Jeb dies, not when time runs out) |
| On an **End** node marked **Fail** that isn't part of a Fail branch | When the contract **fails** |
| Docked onto an objective whose **Objective Options** say *Docked actions happen when it* **Fails** | If **that objective fails**, e.g. a Countdown running out, or an optional objective that's missed |

**Which actions can happen when something fails:** Display Message, Dialog Message, Message Inbox, Change Funds (as a penalty), Give Craft File, Destroy Vessel, Change Vessel Ownership, Change Kerbal Type and Play Cut Scene. Spawn Vessel too, when the objective that fails is optional (otherwise the contract is over). **Not:** Unlock Part, Unlock Tech, Experimental Part and Award Experience (left out, with a warning). **Change Counter** only when the failure also fails the contract, and then it changes on *any* failure of the contract.

Docking keeps the graph tidy: several actions can be stacked under Start or under an objective. Actions can't be docked onto other actions, requirements or logic groups.

Some effects can only happen at certain moments (Unlock Part only at completion, Spawn Kerbal only at acceptance...). The export report says when an action was moved or left out. See [Core Concepts: actions](Core-Concepts#when-actions-happen).

> **Screenshot Placeholder – `actions-placement.png`:** A small graph showing the three placements: a Dialog Message docked to
> Start, a Message Inbox after an objective, and a Change Funds on the Success end node, each with a label.

**The editor's own "Show Screen Message" node isn't available** in the Contract Builder.

---

## Spawn Vessel

*Stock.* Puts a vessel in the world: **landed** or **splashed** at a spot, or **in orbit**. Use it for rescue, repair, salvage and "visit this station" contracts.

| Setting | Notes |
|---|---|
| Player Built / Creator Built | **Creator Built** spawns the craft you pick (saved into the contract's folder). **Player Built** (the default) means the player builds and launches it, so **nothing is spawned**. With [Spawn Options](#spawn-options)' *Just this part*, a Player Built node is spawned as that part instead |
| Vessel | For Creator Built: a craft from the editor's craft list |
| Situation | Landed / splashed (a spot picked on the map) or orbiting (an orbit shaped in the map) |
| Crew | Seats can be filled with **Contract Kerbals** |

**When:** at acceptance (docked to Start, or connected straight after it) or after an objective. Spawning when the contract ends has no effect and is left out.

**With variables:** for a landed vessel, dock **Use Variables** with Latitude/Longitude Number variables to spawn it at a random spot each offer. Use Variables can't dock onto a node that is itself docked, so connect the Spawn Vessel after Start with an arrow rather than docking it to Start.

**Example:** *Recover a Lost Probe*: Spawn Vessel (a probe in orbit) docked at Start → Vessel Recovery (that vessel).

> **Screenshot Placeholder – `node-spawn-vessel.png`:** The Spawn Vessel pane with a craft selected and the orbit editor open in
> the map view.

**Good to know:**

- The spawned vessel then appears in every objective's **vessel picker** under its name.
- The craft file is copied into the exported contract's `Ships\` folder, so sharing the contract folder brings it.
- **Not supported:** spawning on the launch pad or runway.
- More settings (a derelict the player doesn't own, a single part, random crew, a known place, heading/pitch/roll): [Spawn Options](#spawn-options).
- A **player-built vessel** (one the player launches) works like a [Contract Vessel](Nodes-Contract-Setup#contract-vessel): objectives can be about it, and nothing is spawned.
- Related actions: [Destroy Vessel](#destroy-vessel), [Change Vessel Ownership](#change-vessel-ownership), [Destroy Target](Nodes-Vessel#destroy-target) (objective).

---

## Spawn Kerbal

*Stock.* Puts a Kerbal in the world, **landed** at a spot or **in orbit**.

| Setting | Notes |
|---|---|
| Kerbal | From the **Contract Kerbals** roster on the Start node |
| Location | Landed (a spot on a body) or orbit |
| **Stranded** | On: the Kerbal is **not** the player's until picked up, and **joins the crew once recovered**, like the stock rescue contracts. Off: the player owns them straight away |

**When:** only at acceptance: docked to Start, or connected straight after it. Spawning part-way through is an error.

**Example:** *Rescue from Kerbin Orbit*: Spawn Kerbal "Lodrin Kerman", Stranded, in a 120 km orbit → Kerbal Recovery "Lodrin Kerman".

**With variables:** for a landed Kerbal, dock **Use Variables** with Latitude/Longitude Number variables to put them at a random spot each offer. Connect the Spawn Kerbal straight after Start with an arrow (Use Variables can't dock onto a node that is itself docked to Start). The *Mun Rescue Expedition* template does this. See [Use Variables](Nodes-Logic-and-Flow#use-variables).

**More settings:** a known place to spawn at, and which way they face: [Spawn Options](#spawn-options).

### Related

[Kerbal Recovery](Nodes-Kerbals#kerbal-recovery) · [Kerbal Killed](Nodes-Kerbals#kerbal-killed) (failure) · [Remove Kerbal](#remove-kerbal)

---

## Spawn Options

*(CB, Spawnable category.)* More settings for a **Spawn Vessel** or **Spawn Kerbal** node, which are stock nodes and can't take new fields themselves. It doesn't need arrows: place it anywhere and pick the spawn node it changes (so it works for spawns docked to Start too). One Spawn Options per spawn.

Once a **Spawn node** is picked, the settings pane shows only the fields for that kind of node (the *For* column below); *Offset* appears once a known place is picked. A field that's set stays visible, so it can be cleared.

| Field | For | Notes |
|---|---|---|
| Spawn node | both | The Spawn Vessel or Spawn Kerbal node |
| Kerbal from a variable | Kerbal | A Kerbal variable: a new made-up Kerbal spawns each time instead of the picked one, and every mention of the picked Kerbal uses the variable. See [Kerbal variables](Advanced-Variables-and-Expressions#kerbal-variables) |
| Vessel name (optional) | vessel | Replaces the name set on the spawn node. Set it when using *Just this part* without picking a craft (the vessel is otherwise *Unnamed Vessel*) |
| Vessel belongs to | vessel | **Player**, or **NotPlayer**: a derelict or wreck the player can't control (to rescue its crew, salvage it, or hand over later with [Change Vessel Ownership](#change-vessel-ownership)) |
| Vessel type | vessel | How it shows in the map and tracking station: Ship (default), Station, Base, Lander, Rover, Probe, Relay, Plane, Debris, SpaceObject, DroppedPart (e.g. a marker), Unknown |
| Just this part (instead of the craft) | vessel | A part name, e.g. `mk1pod.v2` for a lone capsule. No craft file is needed or copied, so the Spawn Vessel node can be left without a craft (it's still spawned, not treated as a vessel the player builds) |
| Craft file from another mod (instead of the craft) | vessel | A `.craft` file inside GameData, e.g. `ContractPacks/AnomalySurveyor/Monolith/Monolith.craft`. It isn't copied into the contract, so the contract needs that mod; like *Just this part*, the Spawn Vessel node needs no craft |
| Flag | vessel | A flag image inside GameData, e.g. `Squad/Flags/default` |
| Extra crew with random names | vessel | Adds this many made-up Kerbals to the crew. They aren't the player's until recovered, like stock rescue contracts. The craft needs free seats |
| Spawn at a known place | both, landed | The KSC, Island Airfield, an anomaly... (planet packs included), instead of the spot picked on the spawn node |
| Offset from the place (m: x, y, z) | both, landed | In the place's own axes, e.g. `0, 50, 0`; try small values and check in game |
| Height above the ground (m) | vessel, landed | Lift it above the terrain (e.g. on a slope) |
| Heading | both, landed | 0 = north, 90 = east |
| Pitch / Roll | vessel | E.g. roll 90 for a wreck lying on its side |
| Contract Configurator values (advanced) | both | One `key = value` per line, set on the spawn's `VESSEL` or `KERBAL` when exporting, replacing what the nodes set; an empty value removes the key. For what the nodes can't hold: `targetBody = @/targetBody.Parent()`, `ORBIT = CreateOrbit([...], 1)` (an orbit worked out from an expression; it replaces the orbit set on the spawn node), `ORBIT.SMA = @/relay.Orbit().SemiMajorAxis()` (one value of the orbit), `lat = @/siteLat`. `deferVesselCreation` goes on the vessel's SpawnVessel behaviour. Import puts values here |

**Examples:**

- *Rescue the crew of a derelict:* Spawn Vessel (in orbit, no craft needed) + Spawn Options: Vessel name `Derelict Pod`, belongs to NotPlayer, Just this part `mk1pod.v2`, 1 extra crew → objectives to rendezvous and bring them home.
- *Crash site:* Spawn Vessel (landed probe) + Spawn Options: NotPlayer, type Debris, roll 100 → Visit Location near it.
- *Equipment at the KSC:* Spawn Vessel (landed rover) + Spawn Options: Spawn at a known place KSC, offset `0, 100, 0`.

**Good to know:** settings that don't apply are ignored with a warning (e.g. a vessel type on a Spawn Kerbal), and a known place on an orbiting spawn is an error. Random crew have names Contract Configurator makes up when the contract is offered, so objectives can't name them; use Vessel Has Astronauts or vessel recovery instead. For a different made-up Kerbal each time, use *Kerbal from a variable*.

---

## Dialog Message

*Stock.* A pop-up window with a **heading**, the text, and optionally an **instructor portrait** (Gene, Wernher...).

**Example:** docked to Start: heading "Welcome aboard", Gene Kerman: "We've lost contact with Jedmund on the Mun..."

**Good to know:** exported as a Contract Configurator dialog box. A message on the **Success** end is also used as the contract's completion text if Contract Settings doesn't set one.

## Display Message

*Stock.* Like Dialog Message, without a heading or portrait.

> **Screenshot Placeholder – `dialog-in-game.png`:** An exported Dialog Message appearing in flight, with the instructor's
> portrait.

---

## Dialog Box

*(CB)* A pop-up you can lay out yourself: a title, a **picture beside the text**, and optionally more text underneath. Placed like any action (see [When does an action happen?](#when-does-an-action-happen)).

| Field | Notes |
|---|---|
| Title / Title colour | The colour is also used for the name under the picture. **Default** keeps Contract Configurator's colours |
| Position | Left, Center, Right |
| Width (0.1-1 of the screen) | Default 0.5 |
| Height (0 = fit the text) | Or 0.1-1 of the screen |
| Picture | **None**; **Instructor** (Gene, Wernher, Gus, Mortimer, Walt, Linus, or veteran Jeb, Bill, Bob, Val), with an optional **animation** (thumbs up, nod, smile, sigh, disappointed, sad...); **NamedKerbal** (a Kerbal's portrait by name, e.g. a Kerbal the contract spawns); **CrewMember** (one of the crew of the vessel in flight: 1 = the first); **RandomKerbal** (a made-up Kerbal, male or female); **Image** (a picture file in GameData) |
| Image file | For Image: the path inside GameData, without the extension, e.g. `MyPack/Images/station` |
| Name under the picture | Optional: replaces an instructor's name, or captions an image |
| Show the name | Show the instructor's or Kerbal's name |
| Text / Text colour / Font size | Line breaks are kept. Font size 8-60 (default 20) |
| More text (below, full width) | Optional second block, under the picture and text |

**Examples:**

- *Welcome briefing:* docked to Start, Picture Instructor Wernher, animation Wonder, title "A new frontier".
- *Crew reaction:* docked onto a Land on the Mun objective, Picture CrewMember 1, text "One small step...".
- *Mission patch:* on the Success end, Picture Image `MyPack/Images/patch`, "More text" with the debrief.

**Good to know:**

- **CrewMember** uses the crew of the vessel in flight when the box appears; with no crewed vessel (e.g. at the KSC) a made-up Kerbal is shown instead.
- An **image file** that doesn't exist stops Contract Configurator loading the contract, so check the path.
- Like Dialog Message, a Dialog Box on the **Success** end is used as the completion text if Contract Settings doesn't set one.

---

## Message Inbox

*(CB)* A message in the player's **inbox** (the envelope icon), with a subject and text. Quieter than a pop-up, and the player can read it later.

| Field | Notes |
|---|---|
| Subject | Empty: "Message" |
| Message | Required |

**Example:** *Space Hotel*: after the hotel is built, "Hotel open: The first guests are booked. Good work on the hotel!"

---

## Play Cut Scene

*(CB)* Plays a **Contract Configurator cut scene** (camera moves, Kerbal dialogue) from a definition file.

| Field | Notes |
|---|---|
| Cut scene file | Path inside GameData to a CC cut scene `.cfg` |

**Good to know:** writing cut scene definitions is outside the Contract Builder; see Contract Configurator's documentation. The file must ship with your contract (put it in the contract's folder, or your own mod folder).

---

## Change Counter

*(CB)* Adds to, subtracts from, or sets a **counter** that every contract can see: "stations built", "satellites in the weather network". Counters start at 0 and are saved with the game.

| Field | Default | Notes |
|---|---|---|
| Counter name | `stationsBuilt` | Letters, digits and `_`, starting with a letter |
| Change | Add | **Add**, **Subtract**, **Set** |
| Amount | 1 | A number, or an expression worked out when the counter changes, e.g. `@/touristCount` (how many tourists this contract carried) or `@/payload * 2` |
| When | WherePlaced | **WherePlaced**: when its place says (see above). **ContractOffered**: every time the contract is **offered**; dock it to Start |

**Example:** *Weather Satellite* adds 1 to `weatherSatellites` once the satellite is in orbit; *Weather Network Bonus* has **Requires: Counter** `weatherSatellites` at least 3. See the [walkthrough](Template-Walkthroughs#weather-satellite-and-weather-network-bonus-counters).

**Good to know:**

- Counters are shared by **every** contract in the game, including other people's. Use a distinctive name (e.g. `myCustomCounterWeatherSatellites`) for contracts you share.
- In texts and expressions, a counter is `$name`.
- *ContractOffered* changes the counter each time Contract Configurator offers the contract, and offers come and go in the background, so it can change many times. It suits "Set" more than "Add".

### Related

[Requires: Counter](Nodes-Requirements#requires-counter) · [Requires: Expression](Nodes-Requirements#requires-expression) · [Advanced: Variables and Expressions](Advanced-Variables-and-Expressions)

---

## Change Funds

*Stock.* Pays (**add**) or takes (**subtract**) funds.

| Placed... | Add | Subtract |
|---|---|---|
| At acceptance | Added to the **advance** | Left out (warning) |
| After an objective | That objective's **reward** | Left out (warning): objectives can only pay |
| On Success | Added to the **completion reward** | Reduces the completion reward |
| On a Fail branch, or when an objective fails | Left out (warning) | That failure's own **penalty** (the failing objective's `failureFunds`) |
| On a Fail end node outside a Fail branch | Left out (warning) | Added to the contract's **failure penalty** |

**Tip:** for most contracts it's simpler to set the rewards in **Contract Settings** and per-objective rewards in **Objective Options**. Change Funds is handy when a *branch* should pay differently (e.g. two End nodes with different payouts). Changing science or reputation isn't supported; use Contract Settings and Objective Options for those.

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

| Field | Default | Notes |
|---|---|---|
| Kerbal name(s) | | Required. Separate several with commas |
| New type | Crew | Crew, Tourist, Applicant or Unowned |
| New trait | Any | Any: the trait isn't changed. Pilot, Engineer, Scientist... |
| Whenever the contract ends | off | See below |

**Example:** a rescued tourist is so impressed they sign up: after Kerbal Recovery "Bill Smith Kerman" → Change Kerbal Type, Crew, Engineer.

**Whenever the contract ends** (checkbox): the action happens when the contract ends in any way (completed, failed, cancelled or expired), wherever the node is placed. Off, it happens where it's placed. Useful for clean-up, e.g. removing marker vessels however the contract turns out.

---

## Remove Kerbal

*(CB)* Removes named Kerbals from the game **when the contract ends**, wherever you place the node. For Kerbals that only existed for this contract.

| Field | Default | Notes |
|---|---|---|
| Kerbal name(s) | | Required. Separate several with commas |

---

## Destroy Vessel

*(CB)* Removes a vessel **this contract spawned**, a **Contract Vessel** or a **Vessel variable's** vessel. E.g. remove a "decoy" at the end of a test.

**Whenever the contract ends** (checkbox): the action happens when the contract ends in any way (completed, failed, cancelled or expired), wherever the node is placed. Off, it happens where it's placed. Useful for clean-up, e.g. removing marker vessels however the contract turns out.

## Change Vessel Ownership

*(CB)* Gives a vessel to the player (**Player owns it** on), or makes it unowned (off): one **this contract spawned**, a **Contract Vessel** or a **Vessel variable's** vessel. **Whenever the contract ends** works as for Destroy Vessel.

**Example:** the contract spawns a lander for the player to use; if the contract fails it's taken back: Fail end node → Change Vessel Ownership (off). Vessels spawned by Spawn Vessel start out owned by the player.

**Errors (both):** your own vessel (Active Vessel).

---

## Give Craft File

*(CB)* Copies a `.craft` file from GameData into the player's **VAB**, **SPH** or **subassemblies**, so they can launch it.

| Field | Notes |
|---|---|
| Craft file | Path inside GameData, e.g. `MyMod/Ships/Probe.craft` |
| Copy to | VAB, SPH, SubAssembly |
| Whenever the contract ends | Copies it when the contract ends in any way, wherever the node is placed |

**Good to know:** the file must be shipped with the contract (in your own mod folder). The path must end in `.craft`.

---

## Unlock Part

*(CB)* Gives parts **when the contract is completed** (wherever it's placed; the report notes this).

| Field | Default | Notes |
|---|---|---|
| Part name(s) | | Internal names, comma-separated, e.g. `mk1pod.v2` |
| Also research its tech | on | |

## Unlock Tech

*(CB)* Researches tech tree nodes for free **when the contract is completed**. Tech node IDs, e.g. `advRocketry`, `survivability`.

## Experimental Part

*(CB)* **Lends** parts the player hasn't researched yet, from the point where the node is placed.

| Field | Default | Notes |
|---|---|---|
| Part name(s) | | |
| Taken back | ContractEnds | **ContractEnds** or **Never** (they keep it) |

**Example:** the classic "test this new engine": Experimental Part docked to Start (lend the engine) → Part Test.

**Errors:** on a failure path. Given at completion and taken back at completion: kept instead (warning).
