**Category: Contract.** These nodes describe the contract itself rather than something the player does. None of them use arrows. Contract Settings and Contract Group dock onto the Start node, and the others can go anywhere on the canvas. The nodes you dock onto another node to change it (Objective Options, Use Variables and Repeat for Each) are in the Utility category, on the [Logic and Flow](Nodes-Logic-and-Flow#objective-options) page.

| Node | In one line |
|---|---|
| [Contract Settings](#contract-settings) | Description, rewards, penalties, deadline, repeatability, agency, texts |
| [Contract Group](#contract-group) | Which Contract Configurator group the contract belongs to |
| [Contract Vessel](#contract-vessel) | Names a vessel the contract tracks, so objectives can be about different vessels |
| [Contract Variable](#contract-variable) | A body, biome, number or text picked when the contract is offered |
| [Custom Config](#custom-config) | Contract Configurator config typed in, added to the contract as it is |

---

## Contract Settings

Every contract has exactly one, **added automatically and docked to the Start node**. It holds everything about the contract as a whole. It always stays docked to Start: if you drag it away, it goes back.

> **Screenshot Placeholder – `node-contract-settings.png`:** The Contract Settings pane scrolled to show the rewards,
> repeatability and text fields.

### Fields

**Rewards and penalties**

| Field | Default | Notes |
|---|---|---|
| Reward: funds / science / reputation | 10000 / 0 / 5 | Paid when the contract is completed. Each takes a number, a Number variable's name or an expression ([Variables in rewards](Advanced-Variables-and-Expressions#variables-in-rewards)) |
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
| Show steps one at a time | off | Objectives connected in order are hidden until they're the next one, so the player discovers the contract step by step |

**Identity and texts**

| Field | Notes |
|---|---|
| Contract name (optional) | The contract type's name in Contract Configurator, exported as `CB_name` (letters and digits only). Other contracts' **Requires: Contract** use this name. Empty = made from the project's title. Renaming a contract that has already been played makes it a new contract type |
| Agency (optional) | An agency name from `Agents.cfg` (e.g. `Kerbin World-Firsts Record-Keeping Society`). Empty = the group's agency (Jebediah Kerman's Junkyard and Spacecraft Parts Co by default) |
| Target body (optional) | The contract's main body. Affects reward scaling and how Mission Control groups it. Can be a [body variable](#contract-variable) |
| Description | The main text in Mission Control |
| Generic title / Generic description (optional) | Only needed when the title or description uses [variables](#contract-variable); see there |
| Generated story: theme / topic | Only used when there's **no description** (and no project briefing): KSP then writes a three-sentence story, like stock contracts, from the agency and the **theme** (CollectScience, Satellite, Station, Tourism... the list comes from your game, so mods' themes appear too; None = general sentences). Some themes' sentences use the **topic**, usually a place or project: "send a Kerbal to *the Mun*". The story is made when the contract is offered, so each offer gets a different one |
| Synopsis | One-line summary under the title. Empty = made from the description |
| Completion message | Shown when the contract completes. Empty = a standard message |
| Notes | Extra text in the contract's details |
| Tag (optional) | A label other contracts can look for with [Requires: Contract](Nodes-Requirements#requires-contract) (by tag) |
| Sort key (optional) | Mission Control sorts by this instead of the title |

### Example

A one-off milestone contract with an advance and a 90-day deadline: Reward funds `80000`, Advance `20000`, Penalty reputation `15`, Prestige `Significant`, Deadline `90`, Target body `Duna`.

A repeatable supply run: Repeatable **on**, Repeat limit `0`, Max offered/active at once `1`, Prestige `Trivial`.

### Related

[Contract Group](#contract-group): group-wide agency and limits · [Objective Options](Nodes-Logic-and-Flow#objective-options): rewards for individual objectives · [Requirements](Nodes-Requirements): when the contract is offered

---

## Contract Group

Sets the **Contract Configurator group** the contract belongs to, and the **folder in GameData** it's exported to. Without this node, contracts go in the Contract Builder's own group, `ContractBuilder`, exported to `GameData/ContractBuilder/Contracts`. Dock it to the Start node, under Contract Settings.

Groups let several contracts share a display name, a default agency and **group-wide limits**, e.g. "only one contract of my Mun Program at a time".

| Field | Default | Notes |
|---|---|---|
| Group name | ContractBuilder | Letters, digits and `_`. Contracts with the same name share the group |
| Parent group (optional) | | Puts this group **inside** another group, whose limits then also cover this group's contracts. See *Nested groups* below |
| Display name | Contract Builder | Shown in Contract Configurator's windows |
| Agency (optional) | | Default agency for the group's contracts. A contract's own agency overrides it |
| Max. completions (0 = no limit) | 0 | Total completions across **all** the group's contracts |
| Max. at once (0 = no limit) | 0 | How many of the group's contracts can be offered or active at once |
| Folder in GameData | ContractBuilder/Contracts | Where the contracts and the group file are exported, e.g. `MyContractPack/Contracts`. Each contract gets its own folder inside it |
| Loading-screen tips (optional) | | Tips added to KSP's loading screen while the group is installed. Separate several with `|`, e.g. `Calibrating Mun Landers...|Polishing Heat Shields...` |
| Turn off all stock contracts | off | While the group is installed, KSP's own contracts (part tests, satellites, stations, tourism, rescues, world firsts, and the Making History, Breaking Ground and comet ones) aren't offered, and offered or active ones are withdrawn |
| Also turn off (contract types) | | More contract types to turn off, separated by commas: stock class names (`PartTest`, `TourismContract`...), another mod's contract classes, or Contract Configurator contract names |

### Example

You're building a five-contract **Mun Program**. Give each contract a Contract Group with Group name `MunProgram`, Display name `Mun Program`, Agency `Experimental Engineering Group`, Max. at once `1`. Only one Mun Program contract is ever on offer or active.

### Nested groups

A group can sit inside another: give its Contract Group a **Parent group**. The parent's limits count every contract below it, so a `SpaceProgram` parent with *Max. at once 2* over `MunProgram` and `DunaProgram` groups allows two contracts of the whole program at once, while each child keeps its own limits too.

- The parent is set up by any contract whose own Contract Group is called that (its display name, agency and limits). If no contract defines it yet, it's written with just its name and the export notes it.
- Every group in the tree must use the same **Folder in GameData**.
- The whole tree goes in the outermost group's file (`CB_Group_<parent>.cfg`). Loading-screen tips are moved to that outermost group, the only place Contract Configurator reads them.

### Good to know

- Each group is written to its own file next to the exported contracts: `CB_Group_<name>.cfg` (or `CB_ContractGroup.cfg` for the default group), with its child groups inside. Next to it, each export also leaves a `CB_GroupPart_<group>__<contract>.cbpart` working file (KSP ignores these); the group files are rebuilt from them, so group variables and child groups from every contract are kept. **Share that file along with the contract**; see [Sharing Contracts](Sharing-Contracts).
- The last export that uses a group sets its display name, agency and limits, so keep them the same in every contract of the group. Use the same **Folder in GameData** in all of them too, so the group file is written once.
- **Folder in GameData** is for contract packs: export straight into your pack's own folder, and share that folder as it is. Vessels spawned by a contract are found by their path in GameData, so the contract folders must stay where they were exported. If you change the folder, the export warns you about an older copy left in the previous default folder; delete it yourself, or KSP loads the contract twice.
- A contract can only be in one group; two Contract Group nodes is an error.
- **Turning contracts off** affects the player's whole game while the group's file is installed, so say so when you share a pack that does it. Turning off *ExplorationContract* (the world-firsts contracts) also stops KSP's progression contracts; leave it on unless your pack replaces them.
- Contract Configurator's `weight` (how often a contract is offered) and `motivation` are no longer used by Contract Configurator, so there's nothing to set for them.

### Related

[Advanced: Contract Chains and Progression](Advanced-Contract-Chains)

---

## Contract Vessel

Names a **vessel the contract tracks**, e.g. one satellite of a network, a station, or a lander. Once added, it appears in **every vessel picker** (stock nodes included) as **Contract vessel: *name***, so different objectives can be about different vessels.

> **Screenshot Placeholder – `node-contract-vessel.png`:** Three Contract Vessel nodes (CommSat I, II, III) on the canvas, and
> an Orbit Slot node's vessel picker open showing "Contract vessel: CommSat I/II/III".

| Field | Default | Notes |
|---|---|---|
| Vessel name | Vessel 1 | Shown in pickers and in the contract. Must be unique in the contract |
| Identified by | This contract | **This contract**: the first vessel to complete an objective about it becomes this vessel. **An earlier contract**: a vessel another contract already named; this contract is only offered while it exists. **Docking**: the vessel two vessels make when they dock in a Docking objective |
| Docking objective | (none) | Only for *Identified by Docking*: the Docking objective whose docked vessel becomes this vessel. Objectives about it must come after that docking |
| Different from the other contract vessels | on | One craft can't count as two of this contract's vessels |

### Examples

- **Satellite network:** Contract Vessels `CommSat I`, `II`, `III`. Each satellite's objectives (Orbit Slot, relay antenna, vessel type) pick its own contract vessel. See [Template Walkthroughs: Kerbin CommSat Network](Template-Walkthroughs#kerbin-commsat-network-contract-vessels-and-orbit-slots).
- **Assemble in orbit:** Contract Vessels `Core` and `Module`, and a third, `Station`, *Identified by Docking* with the Docking objective (Core docks with Module) picked. After the docking: Reach Orbit (Station, Ap above 250 km).
- **Follow-up contract:** Contract A has a Contract Vessel `Kerbin Station` (This contract). Contract B has a Contract Vessel **with the same name**, Identified by **An earlier contract**, plus objectives like "rendezvous with Kerbin Station". See the Kerbin Station Core / Resupply walkthrough.

### Good to know

- Contract Configurator shares vessel names **between contracts**: that's what makes follow-ups possible, and why names should be distinctive.
- "PlayerVessel" is reserved for the Contract Builder's own use.
- Vessel-to-vessel tests (Test Distance, RemoteTech: Connected to Vessel, Not That Vessel) can point at contract vessels.

### Related

[Advanced: Vessel Tracking](Advanced-Vessel-Tracking) · [Requires: Vessel Exists](Nodes-Requirements#requires-vessel-exists)

---

## Contract Variable

A value Contract Configurator **picks each time it offers the contract**: a celestial body, a biome, a number, or some text. Use it in any text as `@/name` (e.g. a title `Land on @/target`), pick body variables in body dropdowns, and dock [Use Variables](Nodes-Logic-and-Flow#use-variables) onto stock nodes to make them use it. Doesn't need arrows.

> **Screenshot Placeholder – `node-contract-variable.png`:** A Contract Variable pane set to Type Body, Value Preset, Body
> preset "OrbitedNotLanded", Repeat values "NotWhileActive", with the Uncharted Landing title "Uncharted Landing:
> @/target" visible in the title field.

| Field | Notes |
|---|---|
| Variable name | Letters, digits and `_`, starting with a letter. Used as `@/name` |
| Type | **Body**, **Biome**, **Number**, **WholeNumber**, **Text**, **Kerbal** (a new made-up Kerbal), **Vessel** (one of the player's vessels), **Other** (any other Contract Configurator type, from an expression) |
| Contract Configurator type | Type Other: e.g. `List<CelestialBody>` (a list of bodies), `List<string>`, `ScienceSubject`, `Duration` or `bool`. Its Value is always an Expression, e.g. `[ "south", "north" ]` or `HomeWorld().Children()`. Pickers don't offer Other variables; use them in expressions and texts, or as a Repeat for Each list (`@/name`) |
| Kerbal: gender / trait | Type Kerbal, Value Preset; see [Kerbal variables](Advanced-Variables-and-Expressions#kerbal-variables) |
| Vessel: type / situation / at body / empty seats / free docking ports | Type Vessel, Value Preset; see [Vessel variables](Advanced-Variables-and-Expressions#vessel-variables) |
| Value | How the value is chosen; see the table below |
| Body preset | Type Body, Value Preset: see below |
| Biome preset | Type Biome, Value Preset: **WithScienceLeft**, **Any**, **KscBiome** |
| Biome on body | The body a biome preset picks from: a fixed body or a body variable |
| Values (comma separated) | For One of, One contract each and Fixed, e.g. `Mun, Minmus` |
| Range: minimum / maximum | For Range |
| Expression | For Expression: a Contract Configurator expression |
| Belongs to | **ThisContract**, or **Group**: shared by every contract in this contract's group; see [Group variables](Advanced-Variables-and-Expressions#group-variables) |
| Repeat values | **None**, **NotWhileActive** (not the same value as an accepted copy), **NeverRepeat**, and **NotWhileActiveInGroup** / **NeverRepeatInGroup** (the same, across the group's contracts) |
| Wording when unknown (optional) | Replaces `@/name` in the generic title/description, e.g. `an uncharted world` |
| Requirement text (optional) | With text, Mission Control shows "has a value" as a visible requirement |
| Must have a value | On (default): the contract is only offered once the variable has a value. Off: it's offered anyway (e.g. a list that may be empty) |

**Value modes**

| Value | What it does | Example |
|---|---|---|
| **Preset** | A ready-made choice for bodies and biomes; a new Kerbal; one of the player's vessels | A body orbited but not landed on |
| **OneOf** | A random pick from your list, each time it's offered | `Mun, Minmus, Ike` |
| **OneContractEach** | A **separate contract** for every value in the list | One "Moon Flyby" per moon |
| **Range** | A random number between minimum and maximum | `-1` to `5` (a latitude) |
| **Fixed** | One value | `25000` |
| **Expression** | Anything Contract Configurator can calculate | `HomeWorld().Children().Random()` |

**Body presets:** OrbitedNotLanded · ReachedNotOrbited · NextUnreached · AnyOrbited · AnyLandedOn · AnyWithSurface · AnyWithAtmosphere · HomeMoon · HomeWorld. All are worked out from the player's progress when the contract is offered.

### Examples

- **Uncharted Landing:** Body variable `target`, Preset OrbitedNotLanded, Repeat values NotWhileActive. Title `Uncharted Landing: @/target`. A Landed Vessel with Use Variables (body = target).
- **Biome Field Report:** Biome variable `site`, Preset WithScienceLeft on Kerbin; a Collect Science objective whose Biome is `@/site`.
- **Random rescue spot:** Number variables `lat` (Range -1 to 5) and `lon` (Range 22 to 28), used by a Spawn Kerbal and a Go To via Use Variables.

### Good to know

- **If a variable gets no value** (e.g. no body left that's orbited but not landed on), the contract simply **isn't offered**.
- **Generic title and description:** when a title or description uses a variable, Contract Configurator also needs a version **without** it (shown before the value is known). The export makes one automatically, replacing each `@/name` with its *Wording when unknown*, and says so in the export report. You can write your own in Contract Settings. "One contract each" variables don't need this.
- **OneContractEach** names the contracts `CB_<Name>.<value>`, e.g. `CB_MoonFlybyMoon.Mun` (the title "Moon Flyby: @/moon" without punctuation).
- Using `@/name` where no variable has that name stops the export.
- Orbit Slot needs a fixed body (its orbit is worked out from the body's size).

### Related

[Use Variables](Nodes-Logic-and-Flow#use-variables) · [Requires: Expression](Nodes-Requirements#requires-expression) · [Advanced: Variables and Expressions](Advanced-Variables-and-Expressions)

---

## Custom Config

**Contract Configurator config added to the contract as it is**, for anything the Contract Builder has no node for, such as another mod's behaviours. It doesn't need to be connected to anything. [Import](Importing-Contracts) puts the parts of a contract that have no node here.

| What you type | Goes into the contract as |
|---|---|
| `BEHAVIOUR { ... }` | A behaviour |
| `REQUIREMENT { ... }` | A requirement |
| `DATA { ... }`, `DATA_EXPAND { ... }` | Data; the contract's texts and expressions can use its values as `@/name` |
| `PARAMETER { ... }` | A separate objective, done whenever (for one in the flow, use [Custom Objective](Nodes-Logic-and-Flow#custom-objective)) |
| `key = value` | A contract setting, replacing the Contract Builder's own if it writes one too (the export report says so) |

**Example:** a behaviour from another mod, and a contract setting with no field in Contract Settings:

```
weight = 2
BEHAVIOUR
{
	type = SomeModBehaviour
	onState = CONTRACT_SUCCESS
}
```

**Good to know:**

- The Contract Builder doesn't check what's inside; Contract Configurator does when it loads the contract. Watch **Alt+F10** for errors after exporting.
- `name` and `type` of the contract can't be set here.
- Other blocks (anything but the five above) are reported as errors.
- If the `{` and `}` don't match up, the export reports it.
- If the config needs another mod, players need it too; mention it when you share the contract.

### Related

[Custom Objective](Nodes-Logic-and-Flow#custom-objective) · [Importing Contracts](Importing-Contracts)
