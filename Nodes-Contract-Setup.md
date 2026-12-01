# Contract Setup Nodes

**Category: Contract.** These nodes describe the contract itself rather than something the player does. None of them
use arrows. Contract Settings and Contract Group dock onto the Start node, Objective Options and Use Variables dock
onto the node they change, and the others can go anywhere on the canvas.

| Node | In one line |
|---|---|
| [Contract Settings](#contract-settings) | Description, rewards, penalties, deadline, repeatability, agency, texts |
| [Contract Group](#contract-group) | Which Contract Configurator group the contract belongs to |
| [Objective Options](#objective-options) | Gives one objective its own text, rewards and flags |
| [Contract Vessel](#contract-vessel) | Names a vessel the contract tracks, so objectives can be about different vessels |
| [Contract Variable](#contract-variable) | A body, biome, number or text picked when the contract is offered |
| [Use Variables](#use-variables) | Makes a node use variables instead of its fixed settings |

---

## Contract Settings

Every contract has exactly one, **added automatically and docked to the Start node**. It holds everything about the
contract as a whole. It always stays docked to Start: if you drag it away, it goes back.

> 📷 **Screenshot – `node-contract-settings.png`:** The Contract Settings pane scrolled to show the rewards,
> repeatability and text fields.

### Fields

**Rewards and penalties**

| Field | Default | Notes |
|---|---|---|
| Reward: funds / science / reputation | 10000 / 0 / 5 | Paid when the contract is completed |
| Advance funds (on accept) | 0 | Paid when the player accepts |
| Penalty: funds / reputation | 0 / 5 | Lost if the contract fails or is cancelled |

Contract Configurator scales these by the game's difficulty settings and the **target body**, like stock contracts.

**Offering and repeating**

| Field | Default | Notes |
|---|---|---|
| Repeatable | off | Off: can be completed once. On: offered again after completion |
| Repeat limit (0 = unlimited) | 0 | With Repeatable on: total number of completions |
| Max offered/active at once | 1 | How many copies can be offered or active at the same time (0 = no limit) |
| Prestige | Any | Trivial / Significant / Exceptional (or two adjacent levels). Mission Control's stars, and which "slots" it can be offered in |
| Offer expires after at least / at most (days) | 0 / 0 | 0 = Contract Configurator's defaults (5 and 100 days) |
| Can be declined | on | |
| Accept automatically | off | Accepted the moment it's offered; never appears as an offer. Good for story contracts |
| Deadline (days, 0 = none) | 0 | Time from acceptance to completion |
| Can be cancelled | on | |

**Identity and texts**

| Field | Notes |
|---|---|
| Agency (optional) | An agency name from `Agents.cfg` (e.g. `Kerbin World-Firsts Record-Keeping Society`). Empty = the group's agency (Jebediah Kerman's Junkyard and Spacecraft Parts Co by default) |
| Target body (optional) | The contract's main body. Affects reward scaling and how Mission Control groups it. Can be a [body variable](#contract-variable) |
| Description | The main text in Mission Control |
| Generic title / Generic description (optional) | Only needed when the title or description uses [variables](#contract-variable); see there |
| Synopsis | One-line summary under the title. Empty = made from the description |
| Completion message | Shown when the contract completes. Empty = a standard message |
| Notes | Extra text in the contract's details |
| Tag (optional) | A label other contracts can look for with [Requires: Contract](Nodes-Requirements#requires-contract) (by tag) |
| Sort key (optional) | Mission Control sorts by this instead of the title |

### Example

A one-off milestone contract with an advance and a 90-day deadline: Reward funds `80000`, Advance `20000`, Penalty
reputation `15`, Prestige `Significant`, Deadline `90`, Target body `Duna`.

A repeatable supply run: Repeatable **on**, Repeat limit `0`, Max offered/active at once `1`, Prestige `Trivial`.

### Related

- [Contract Group](#contract-group): group-wide agency and limits
- [Objective Options](#objective-options): rewards for individual objectives
- [Requirements](Nodes-Requirements): when the contract is offered

---

## Contract Group

Sets the **Contract Configurator group** the contract belongs to, and the **folder in GameData** it's exported to.
Without this node, contracts go in the Contract Builder's own group, `ContractBuilder`, exported to
`GameData/ContractBuilder/Contracts`. Dock it to the Start node, under Contract Settings.

Groups let several contracts share a display name, a default agency and **group-wide limits**, e.g. "only one
contract of my Mun Program at a time".

| Field | Default | Notes |
|---|---|---|
| Group name | ContractBuilder | Letters, digits and `_`. Contracts with the same name share the group |
| Display name | Contract Builder | Shown in Contract Configurator's windows |
| Agency (optional) | | Default agency for the group's contracts. A contract's own agency overrides it |
| Max. completions (0 = no limit) | 0 | Total completions across **all** the group's contracts |
| Max. at once (0 = no limit) | 0 | How many of the group's contracts can be offered or active at once |
| Folder in GameData | ContractBuilder/Contracts | Where the contracts and the group file are exported, e.g. `MyContractPack/Contracts`. Each contract gets its own folder inside it |

### Example

You're building a five-contract **Mun Program**. Give each contract a Contract Group with Group name `MunProgram`,
Display name `Mun Program`, Agency `Experimental Engineering Group`, Max. at once `1`. Only one Mun Program contract
is ever on offer or active.

### Good to know

- Each group is written to its own file next to the exported contracts: `CB_Group_<name>.cfg` (or
  `CB_ContractGroup.cfg` for the default group). **Share that file along with the contract**; see
  [Sharing Contracts](Sharing-Contracts).
- The last export that uses a group sets its display name, agency and limits, so keep them the same in every
  contract of the group. Use the same **Folder in GameData** in all of them too, so the group file is written once.
- **Folder in GameData** is for contract packs: export straight into your pack's own folder, and share that folder
  as it is. Vessels spawned by a contract are found by their path in GameData, so the contract folders must stay
  where they were exported. If you change the folder, the export warns you about an older copy left in the previous
  default folder; delete it yourself, or KSP loads the contract twice.
- A contract can only be in one group; two Contract Group nodes is an error.

### Related

[Advanced: Contract Chains and Progression](Advanced-Contract-Chains)

---

## Objective Options

**Docks onto an objective node** (stock or Contract Builder, e.g. Orbit, Landed Vessel, Visit Location) and changes
how that one objective looks and pays.

> 📷 **Screenshot – `node-objective-options.png`:** An Orbit node with Objective Options docked underneath, and the
> Objective Options pane showing a custom objective text, a funds reward and Optional ticked.

| Field | Notes |
|---|---|
| Objective text (optional) | Replaces the objective's line in the contract |
| Notes | Extra text under the objective |
| Message when completed | Shown when this objective completes |
| Reward: funds / science / reputation | Paid when this objective completes |
| Penalty: funds / reputation | Lost if this objective fails |
| Optional | The contract can complete without it. It still pays its own rewards if done |
| Hidden until completed | The player doesn't see it until it's done (surprise bonuses) |
| Hide sub-objectives | Show only this objective's text, not the details inside it (e.g. the individual orbit limits) |
| Once complete | **Default** (Contract Configurator's choice for that objective type), **Lock when complete**, or **Keep updating** (can become incomplete again) |
| Sub-objectives in order | The objectives inside this one must be completed in order |

### Examples

- **Bonus objective:** an unconnected **Plant Flag** with Objective Options → Optional **on**, Reward funds `15000`,
  Objective text `Bonus: plant a flag anywhere on the Mun`.
- **Hidden surprise:** a **Visit Location** at an anomaly with Hidden until completed **on** and Reward science `50`.
- **Must still be true at the end:** in a chain "Orbit Minmus → Dock with the station", Orbit locks once done. Set
  Once complete to **Keep updating** if leaving orbit should un-tick it.

### Good to know

- Per-objective funds must be positive. A **Change Funds** node that *removes* funds after an objective is left out
  with a warning.
- A **Change Funds** node *adding* funds after an objective is merged into that objective's reward.
- It can only be docked onto an objective. (Projects made with an earlier version may have it docked elsewhere,
  which is an error on export.)

### Related

[Core Concepts: passed steps stay passed](Core-Concepts#arrows-mean-then)

---

## Contract Vessel

Names a **vessel the contract tracks**, e.g. one satellite of a network, a station, or a lander. Once added, it
appears in **every vessel picker** (stock nodes included) as **Contract vessel: *name***, so different objectives
can be about different vessels.

> 📷 **Screenshot – `node-contract-vessel.png`:** Three Contract Vessel nodes (CommSat I, II, III) on the canvas, and
> an Orbit Slot node's vessel picker open showing "Contract vessel: CommSat I/II/III".

| Field | Default | Notes |
|---|---|---|
| Vessel name | Vessel 1 | Shown in pickers and in the contract. Must be unique in the contract |
| Identified by | This contract | **This contract**: the first vessel to complete an objective about it becomes this vessel. **An earlier contract**: a vessel another contract already named; this contract is only offered while it exists |
| Different from the other contract vessels | on | One craft can't count as two of this contract's vessels |

### Examples

- **Satellite network:** Contract Vessels `CommSat I`, `II`, `III`. Each satellite's objectives (Orbit Slot, relay
  antenna, vessel type) pick its own contract vessel. See
  [Template Walkthroughs: Kerbin CommSat Network](Template-Walkthroughs#kerbin-commsat-network-contract-vessels-and-orbit-slots).
- **Follow-up contract:** Contract A has a Contract Vessel `Kerbin Station` (This contract). Contract B has a
  Contract Vessel **with the same name**, Identified by **An earlier contract**, plus objectives like "rendezvous
  with Kerbin Station". See the Kerbin Station Core / Resupply walkthrough.

### Good to know

- Contract Configurator shares vessel names **between contracts**: that's what makes follow-ups possible, and why
  names should be distinctive.
- "PlayerVessel" is reserved for the Contract Builder's own use.
- Vessel-to-vessel tests (Test Distance, RemoteTech: Connected to Vessel, Not That Vessel) can point at contract
  vessels.

### Related

[Advanced: Vessel Tracking](Advanced-Vessel-Tracking) · [Requires: Vessel Exists](Nodes-Requirements#requires-vessel-exists)

---

## Contract Variable

A value Contract Configurator **picks each time it offers the contract**: a celestial body, a biome, a number, or
some text. Use it in any text as `@/name` (e.g. a title `Land on @/target`), pick body variables in body dropdowns,
and dock [Use Variables](#use-variables) onto stock nodes to make them use it. Doesn't need arrows.

> 📷 **Screenshot – `node-contract-variable.png`:** A Contract Variable pane set to Type Body, Value Preset, Body
> preset "OrbitedNotLanded", Repeat values "NotWhileActive", with the Uncharted Landing title "Uncharted Landing:
> @/target" visible in the title field.

| Field | Notes |
|---|---|
| Variable name | Letters, digits and `_`, starting with a letter. Used as `@/name` |
| Type | **Body**, **Biome**, **Number**, **WholeNumber**, **Text** |
| Value | How the value is chosen; see the table below |
| Body preset | Type Body, Value Preset: see below |
| Biome preset | Type Biome, Value Preset: **WithScienceLeft**, **Any**, **KscBiome** |
| Biome on body | The body a biome preset picks from: a fixed body or a body variable |
| Values (comma separated) | For One of, One contract each and Fixed, e.g. `Mun, Minmus` |
| Range: minimum / maximum | For Range |
| Expression | For Expression: a Contract Configurator expression |
| Repeat values | **None**, **NotWhileActive** (not the same value as an accepted copy), **NeverRepeat** |
| Wording when unknown (optional) | Replaces `@/name` in the generic title/description, e.g. `an uncharted world` |
| Requirement text (optional) | With text, Mission Control shows "has a value" as a visible requirement |

**Value modes**

| Value | What it does | Example |
|---|---|---|
| **Preset** | A ready-made choice for bodies and biomes | A body orbited but not landed on |
| **OneOf** | A random pick from your list, each time it's offered | `Mun, Minmus, Ike` |
| **OneContractEach** | A **separate contract** for every value in the list | One "Moon Flyby" per moon |
| **Range** | A random number between minimum and maximum | `-1` to `5` (a latitude) |
| **Fixed** | One value | `25000` |
| **Expression** | Anything Contract Configurator can calculate | `HomeWorld().Children().Random()` |

**Body presets:** OrbitedNotLanded · ReachedNotOrbited · NextUnreached · AnyOrbited · AnyLandedOn · AnyWithSurface ·
AnyWithAtmosphere · HomeMoon · HomeWorld. All are worked out from the player's progress when the contract is offered.

### Examples

- **Uncharted Landing:** Body variable `target`, Preset OrbitedNotLanded, Repeat values NotWhileActive. Title
  `Uncharted Landing: @/target`. A Landed Vessel with Use Variables (body = target).
- **Biome Field Report:** Biome variable `site`, Preset WithScienceLeft on Kerbin; a Science Experiment with Use
  Variables (biome = site).
- **Random rescue spot:** Number variables `lat` (Range -1 to 5) and `lon` (Range 22 to 28), used by a Spawn Kerbal
  and a Go To via Use Variables.

### Good to know

- **If a variable gets no value** (e.g. no body left that's orbited but not landed on), the contract simply **isn't
  offered**.
- **Generic title and description:** when a title or description uses a variable, Contract Configurator also needs
  a version **without** it (shown before the value is known). The export makes one automatically, replacing each
  `@/name` with its *Wording when unknown*, and says so in the export report. You can write your own in Contract
  Settings. "One contract each" variables don't need this.
- **OneContractEach** names the contracts `CB_<Name>.<value>`, e.g. `CB_MoonFlybyMoon.Mun` (the title "Moon Flyby: @/moon" without punctuation).
- Using `@/name` where no variable has that name stops the export.
- Orbit Slot needs a fixed body (its orbit is worked out from the body's size).

### Related

[Use Variables](#use-variables) · [Requires: Expression](Nodes-Requirements#requires-expression) ·
[Advanced: Variables and Expressions](Advanced-Variables-and-Expressions)

---

## Use Variables

**Docks onto a node** to make it use variables instead of its fixed settings. This is how **stock** nodes, which
only offer fixed bodies and positions, use variables.

| Field | Applies to | Effect |
|---|---|---|
| Celestial body | Objectives (Landed, Orbit, SOI Reached, Science Experiment, ...) | Uses a **Body** variable instead of the body set on the node |
| Biome | Science Experiment, Landed/Splashed/Flying | Must happen in a **Biome** variable's biome |
| Latitude / Longitude | **Go To**, **Fly Through**, landed **Spawn Kerbal** and **Spawn Vessel** | Uses **Number** variables for the position |

> 📷 **Screenshot – `node-use-variables.png`:** A Go To node with Use Variables docked underneath, and the Use
> Variables pane showing Latitude = @/rescueLat and Longitude = @/rescueLon.

### Example

"Land within 300 m of a random spot near the crash site": Number variables `siteLat` (Range -1 to 5) and `siteLon`
(Range 22 to 28), a **Go To** on the Mun at roughly that place, and Use Variables docked onto it with Latitude =
`@/siteLat`, Longitude = `@/siteLon`. Dock another Use Variables onto a landed **Spawn Kerbal** with the same
variables and the stranded Kerbal appears at the waypoint.

### Good to know

- The node it's docked onto keeps its own settings as placeholders: the body it shows, the spot on the map. The
  variables replace them on export.
- Latitude/longitude variables must be **Number** (or Whole Number) variables.
- It docks onto objectives and onto Spawn Kerbal and Spawn Vessel nodes, but not onto a node that is itself docked.
  To give a Spawn Kerbal or Spawn Vessel a random position, connect it straight after Start with an arrow (it still
  happens on acceptance), then dock the Use Variables onto it.
- For Fly Through, the height above the terrain is worked out at the node's fixed spot.
- If the docked node has nothing the variable could replace, you get a warning.

### Related

[Contract Variable](#contract-variable) · [Template Walkthroughs: Mun Rescue Expedition](Template-Walkthroughs#mun-rescue-expedition-the-showcase)
