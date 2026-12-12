These nodes shape **how** the player works through the contract: order, choice, limits and time. The last three are add-ons you dock onto another node to change it. Most are in the **Utility** category.

| Node | Category | In one line |
|---|---|---|
| [Start node](#start-node) | (always present) | Where the contract begins: on acceptance |
| [End nodes](#end-nodes-success-and-fail) | (node setting) | Finish the contract with Success or Fail |
| [All Of](#all-of) | Utility | Every branch, in any order |
| [Any Of](#any-of) | Utility | Any one branch |
| [At Least N](#at-least-n) | Utility | N of the branches, in any order |
| [At Most N](#at-most-n) | Utility | A limit: doing more than N branches fails the contract |
| [None Of](#none-of) | Utility | A rule: doing any of the branches fails the contract |
| [Always True](#always-true) | Utility | A step that passes immediately |
| [Time Since Node](#time-since-node) | Utility | Wait a time after an earlier step |
| [Time Since Accepted](#time-since-accepted) | Utility | Wait a time after acceptance |
| [Countdown](#countdown) | Utility | A time limit for the contract |
| [Mission Clock](#mission-clock) | Utility | Shows elapsed time in the contract |
| [Custom Objective](#custom-objective) | Utility | A Contract Configurator PARAMETER typed in |
| [Objective Options](#objective-options) | Utility | Docked onto an objective or group: its own text, rewards and flags |
| [Use Variables](#use-variables) | Utility | Docked onto a node: makes it use variables instead of its fixed settings |
| [Repeat for Each](#repeat-for-each) | Utility | Docked onto an objective or group: repeats it for each body or biome in a list |

---

## Start node

Always present, and can't be deleted. The contract begins here when the player **accepts** it.

- Draw arrows from Start to the first objective(s).
- **Actions docked to Start** happen on acceptance: spawn a vessel or Kerbal, send a message, pay an advance.
- Contract Settings is always docked here, and Contract Group docks here too.
- Objectives can't be docked to Start: leave them unconnected to make them "any time" objectives.
- Its settings pane shows **Contract Kerbals**: the roster of named Kerbals that Spawn Kerbal, Kerbal Recovery and Kerbal Killed pick from. Create a Kerbal here (e.g. "Jedmund Kerman") before a Spawn Kerbal node can use them.

> **Screenshot Placeholder – `node-start-kerbals.png`:** The Start node selected, with the Contract Kerbals pane showing the
> Contract Kerbals list and a custom Kerbal being added.

---

## End nodes (Success and Fail)

Any step of the flow can end the contract: in the node's settings, tick **End node**, then choose **Success** or **Fail** in the **Contract End** section. You can also give it end text.

The checkbox and the Contract End section aren't offered on nodes that aren't steps: docked nodes, Contract Settings, Contract Group, Contract Variable, Contract Vessel, Objective Options, Use Variables, requirements, logic groups (put the End on the node their branches join, or later), and whole-contract rules (Mission Clock, Countdown, Flight Conditions with *Fail the contract if not met*). If an older project has it ticked on one of these, it's still shown so you can untick it, and the export reports an error.

- **Success:** reaching it completes the contract. A chain whose last node has no arrows onward also completes the contract when that node completes, so you don't strictly need a Success end node.
- **Fail:** a branch that can **only** lead to a Fail end becomes a **failure condition** that applies to the whole contract.

**Example:** Start → **Kerbal Killed** (Jedmund Kerman), marked as a **Fail** end. If Jedmund dies at any point, the contract fails.

**Rules for failure branches:** the branch must start with a node holding exactly **one** test, followed only by action nodes (e.g. a message). More is reported as an error. The test can be **any objective**: "Start → Landed Vessel (Kerbin) → Fail" fails the contract if the vessel lands on Kerbin. See [Failure, Timing and Limits](Advanced-Failure-and-Timing).

---

## The logic groups

All the groups work the same way:

1. Draw an arrow from the group node to the **first objective of each branch**.
2. A branch can be a **chain** of objectives; within a branch they're done in order.
3. Every branch must end with an arrow to the **same next node**: the "join", e.g. Return Home, a message, or another group.
4. Everything from the join onward is in order again.

```
                    ┌──▶ [A1] ──▶ [A2] ──┐
[Start] ──▶ [All Of]┼──▶ [B] ────────────┼──▶ [Return Home]
                    └──▶ [C] ────────────┘
```

> **Screenshot Placeholder – `node-all-of-branches.png`:** An All Of node with three branches (one of them a two-step chain)
> all rejoining at a Return Home node.

Shared settings:

| Field | Default | Notes |
|---|---|---|
| **Same vessel for all** | on | All Of / Any Of / At Least N. **On**: one vessel must complete all the branches (e.g. a Grand Tour). **Off**: any vessel can complete each branch. Steps *after* the group aren't tied to that vessel unless they pick the same [Contract Vessel](Nodes-Contract-Setup#contract-vessel) |
| **Text in the contract (optional)** | | Replaces the group's default line in the player's contract |

Groups can be **nested** (a branch can contain another group) and **repeated** along the chain.

A group needs **at least two branches**: the export finds the node they rejoin at from where they meet. For a group around a single chain (e.g. to give it a vessel or a text of its own), add an **Always True** node as a second branch, with an arrow to the same next node.

Dock an [Objective Options](#objective-options) node onto a group to give the group's line its own text, rewards, notes or flags (Optional, Hidden...), as for an objective. Inside a group with *Same vessel for all* on, a Docking or Distance step whose vessel is *Any* uses the group's vessel.

**Errors you might see:**

- "Every branch after *group* must lead to the same next node": a branch ends somewhere else, or not at all.
- "Inside a logic group's branch, a node needs exactly one arrow onward."
- "*Group* needs arrows to the first objective of each branch."

### All Of

**Every** branch must be completed, in any order.

**Example:** "Take a crew report, a surface sample and an EVA report on the Mun, in any order, then return home." Three Collect Science branches → All Of → join at Return Home.

### Any Of

**Any one** branch is enough.

**Example:** "Land on the Mun **or** on Minmus." Two Landed Vessel branches joining at Return Home.

(Several arrows out of an ordinary node also mean "one of these paths", but without a shared join. Any Of is clearer, and lets you continue afterwards.)

### At Least N

At least **How many branches** of them must be completed, in any order. N must be between 1 and the number of branches.

**Example:** "Visit at least 3 of these 5 anomalies." Five Visit Location branches, At Least N with `3`.

### At Most N

A **limit**, not a step. It counts as done straight away, so the join follows at once. If the player completes **more than** *Most branches allowed* of the branches, by any vessel and at any time, the contract **fails**. Use `0` for things that must not happen at all.

**Example:** "Visit no more than two of these four sites": At Most N with `2` and four Visit Location branches. Remember that limits count **every** vessel.

For "none of these may happen", use **None Of** (it reads better in the contract than At Most 0).

### None Of

A **rule**, not a step. It counts as done straight away, so the join follows at once. If the player completes **any** of its branches, by any vessel and at any time from acceptance, the contract **fails**.

**Example:** "Land on the Mun, but don't touch Minmus while this contract runs." None Of with one branch, **Landed Vessel: Minmus**, joining at **Land on the Mun**. Remember that rules count **every** vessel: a landing on Minmus by any craft fails the contract.

**None Of or a Fail branch?** They do the same job. A Fail branch (objective → Fail end) can also run actions when it fails (a message, a penalty); None Of keeps several "don'ts" under one line in the contract.

---

## Always True

A step that passes immediately. It's removed on export and is mostly useful as a tidy join point or placeholder. (Its opposite, Always False, can't be exported and is hidden.)

**Docking:** the Mission Builder lets Always True, Time Since Node, Time Since Accepted and stock tests such as Reach Altitude and Crew Count dock onto other nodes. In the Contract Builder they can't be docked; connect them with arrows.

---

## Time Since Node

Waits a set time after an **earlier node** completed. Use **greater than**: "at least N time after".

**Example:** "Two days after reaching orbit, take a crew report": Orbit → **Time Since Node** (node: the Orbit node, greater than 2 days) → Science Experiment (crew report).

**It only waits.** It doesn't check that the vessel *stays* in orbit during those days. See [Failure, Timing and Limits](Advanced-Failure-and-Timing#holding-a-condition-for-a-time).

**Good to know:** only **greater than** works as an objective. To set a time *limit*, put a time node (greater than N) on a **failure branch**: Start → Time Since Accepted (greater than 30 days), marked as a **Fail** end node, means "fail if 30 days pass". That becomes a timer that fails the contract. A [Countdown](#countdown) does the same job more directly.

## Time Since Accepted

The stock *Time of Mission* node, renamed for contracts: a set time must have passed **since the contract was accepted**. Same rules as Time Since Node.

---

## Countdown

A **time limit**. Leave it **unconnected**. If the time runs out before the contract is completed, the contract fails.

| Field | Default | Notes |
|---|---|---|
| Time limit (days) | 10 | |
| Starts | ContractAccepted | Or **NextLaunch**: the clock starts at the next launch |

Projects made with an earlier version may have had *Running out fails the contract* turned off. That option was removed (the contract could then never be completed once time ran out); such projects now export with a warning, and the countdown fails the contract.

**Example:** "Reach orbit within 3 days of your next launch": Countdown, 3 days, Starts NextLaunch.

**A message when time runs out:** dock **Objective Options** onto the Countdown with *Docked actions happen when it* set to **Fails**, and dock a **Dialog Message** ("Out of time!") onto the Countdown too.

**Versus the deadline:** Contract Settings' *Deadline* is the simple "complete within N days of acceptance". Countdown adds the **NextLaunch** start.

## Mission Clock

Shows how long the contract has been running. It's **always complete**, so it's informational only. Leave it unconnected.

| Field | Notes |
|---|---|
| Starts | **ContractAccepted**, **NextLaunch**, or **ObjectiveCompleted** (when the Start objective is completed) |
| Start objective | Used with ObjectiveCompleted: pick the objective node |
| Stops | **ContractCompleted**, or **ObjectiveCompleted** (when the Stop objective is completed) |
| Stop objective | Used with ObjectiveCompleted: pick the objective node |

**Example:** time the landing: Starts ObjectiveCompleted with *Reach Mun orbit* picked, Stops ObjectiveCompleted with *Land on the Mun* picked.

**Good to know:** the picked node must become an objective in the contract (not an action, logic group or Start), otherwise the export reports an error.

---

## Custom Objective

An objective written as **Contract Configurator config**: one `PARAMETER` block, exported exactly as typed, at its place in the flow. Use it for parameter types the Contract Builder has no node for, including ones added by other mods. [Import](Importing-Contracts) puts such objectives here.

| Field | What it does |
|---|---|
| Vessel | **Any**: the block is exported as it is. A vessel: the block goes in a vessel group for that vessel, like other objectives |
| Contract Configurator PARAMETER | One `PARAMETER { ... }` block (or just its contents: `type = ...` and the rest) |

**Example:** a parameter from another mod:

```
PARAMETER
{
	type = SomeModParameter
	targetBody = Duna
	someSetting = 3
}
```

**Good to know:**

- The Contract Builder doesn't check what's inside; Contract Configurator does when it loads the contract. Watch **Alt+F10** for errors after exporting.
- If the block has a `name`, it keeps it (unless another objective already has that name). Without one, it's named after the node.
- One block per node. For several parameters that belong together, put them inside one block (e.g. a `VesselParameterGroup` with them inside).
- If the `{` and `}` don't match up, the export reports it.
- If the parameter comes from another mod, players need that mod too; the Contract Builder can't tell, so mention it when you share the contract.

### Related

[Custom Config](Nodes-Contract-Setup#custom-config) · [Importing Contracts](Importing-Contracts)

---

## Objective Options

**Docks onto an objective node** (stock or Contract Builder, e.g. Orbit, Landed Vessel, Visit Location), or onto a **logic group** (All Of, Any Of, At Least N, At Most N, None Of), and changes how that one objective or group looks and pays. On a logic group it changes the group's own line in the contract (with *Same vessel for all*, the vessel group's).

> **Screenshot Placeholder – `node-objective-options.png`:** An Orbit node with Objective Options docked underneath, and the
> Objective Options pane showing a custom objective text, a funds reward and Optional ticked.

The settings pane shows only the fields that apply to the node it's docked onto: the **Timer** fields on Time Since Node and Time Since Accepted, **Hide the vessel line** on objectives about a vessel, **Hidden until it's the next step** on a step after another objective, and **Must NOT be true** and **Docked actions happen when it** on objectives (not logic groups). Undocked, it shows everything. A field that's set stays visible wherever it's docked, so it can be cleared.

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
| Docked actions happen when it | **Completed** (default), or **Fails**: actions docked onto this objective happen if it fails instead. Only some objectives can fail: a Countdown, No Staging, Flight Conditions with *Fail the contract if not met*... (a Fail branch's actions already happen when it fails) |
| Hidden until it's the next step | For a step in a chain: hidden until the steps before it are done (Contract Settings' *Show steps one at a time* does this for every step) |
| Must NOT be true | Turns the objective around: met while its conditions are **not**, e.g. Landed Vessel becomes "not landed". To fail the contract when something happens, use a Fail branch instead |
| Hide the vessel line | For objectives about a specific vessel (a Contract Vessel, or *your vessel* after it's identified): don't show the extra "Vessel: *name*" line under the objective |
| Timer: duration | **Time Since Node** and **Time Since Accepted** objectives only. Replaces the node's time. A plain number is seconds (`90`); or whole numbers with units `y`, `d`, `h`, `m` (minutes), `s`: `10d`, `1y`, `1d 6h`, `2h 30m`. Days and years follow the game's calendar (6-hour Kerbin days or 24-hour Earth days), so `10d` is ten days either way; the node's own time is a fixed number of seconds. Empty = the node's time |
| Timer: text before it starts / while counting / when done | **Time Since Node** and **Time Since Accepted** objectives only. Replace Contract Configurator's timer texts. Empty = its own text |
| Contract Configurator values (advanced) | One `key = value` per line, set straight on the exported parameter, replacing what the node itself sets. For settings the node's fields can't hold, e.g. an expression: `minPeA = @/targetBody.AtmosphereAltitude() + 5000`. See below |

### Examples

- **Bonus objective:** an unconnected **Plant Flag** with Objective Options → Optional **on**, Reward funds `15000`, Objective text `Bonus: plant a flag anywhere on the Mun`.
- **Hidden surprise:** a **Visit Location** at an anomaly with Hidden until completed **on** and Reward science `50`.
- **Friendlier timer:** a Time Since Node of 2 days with Timer texts `Waiting to reach orbit`, `Orbit for`, `Long enough!`.
- **Must still be true at the end:** in a chain "Orbit Minmus → Dock with the station", Orbit locks once done. Set Once complete to **Keep updating** if leaving orbit should un-tick it.

### Contract Configurator values

For settings the node has no field for, or that need an expression. Each line is `key = value`:

- A key of the objective itself (`minPeA`, `minCrew`, `biome`, `targetBody`...) is set on its main parameter (for Reach Orbit, the Orbit parameter; for Flight Conditions, ReachState...).
- A shared setting (`title`, `rewardFunds`, `notes`, `optional`, `hidden`, `disableOnStateChange`...) is set on the objective's outer parameter, like the fields above.
- `Type.key` picks the first parameter of that type in the objective, e.g. `VesselParameterGroup.duration = 2d` (keep the vessel's conditions for 2 days) or `HasCrew.title = A pilot aboard`.
- An empty value (`maxCrew =`) removes that setting. Several lines with the same key give a list (e.g. two `part` lines).
- `name` and `type` can't be changed.
- `@/targetBody` is the contract's **Target body** in Contract Settings, not the objective's body. With no Target body it's nothing, and a number worked out from it is 0 (e.g. `@/targetBody.AtmosphereAltitude() + 5000` gives 5000), so the export warns. Use a body variable or e.g. `HomeWorld()` instead.

The values replace the node's own after everything else, and the export doesn't check them, but Contract Configurator does when it loads the contract (watch **Alt+F10**). Import fills this box with whatever a contract pack's objective has that the node can't show.

### Good to know

- Per-objective funds must be positive. A **Change Funds** node that *removes* funds after an objective is left out with a warning.
- A **Change Funds** node *adding* funds after an objective is merged into that objective's reward.
- It can only be docked onto an objective or a logic group. (Projects made with an earlier version may have it docked elsewhere, which is an error on export.)
- The timer and vessel-line options are ignored, with a warning, on objectives they don't apply to.

### Related

[Core Concepts: passed steps stay passed](Core-Concepts#arrows-mean-then)

---

## Use Variables

**Docks onto a node** to make it use variables instead of its fixed settings. This is how **stock** nodes, which only offer fixed bodies and positions, use variables.

The settings pane shows only the fields that apply to the node it's docked onto (latitude and longitude only on Go To, Fly Through, Spawn Vessel and Spawn Kerbal; body and biome only on objectives). A field that's set stays visible, so it can be cleared.

| Field | Applies to | Effect |
|---|---|---|
| Celestial body | Objectives (Landed, Orbit, SOI Reached, Collect Science, ...) | Uses a **Body** variable instead of the body set on the node |
| Biome | Collect Science, Landed/Splashed/Flying | Must happen in a **Biome** variable's biome |
| Latitude / Longitude | **Go To**, **Fly Through**, landed **Spawn Kerbal** and **Spawn Vessel** | Uses **Number** variables for the position |

> **Screenshot Placeholder – `node-use-variables.png`:** A Go To node with Use Variables docked underneath, and the Use
> Variables pane showing Latitude = @/rescueLat and Longitude = @/rescueLon.

### Example

"Land within 300 m of a random spot near the crash site": Number variables `siteLat` (Range -1 to 5) and `siteLon` (Range 22 to 28), a **Go To** on the Mun at roughly that place, and Use Variables docked onto it with Latitude = `@/siteLat`, Longitude = `@/siteLon`. Dock another Use Variables onto a landed **Spawn Kerbal** with the same variables and the stranded Kerbal appears at the waypoint.

### Good to know

- The node it's docked onto keeps its own settings as placeholders: the body it shows, the spot on the map. The variables replace them on export.
- Latitude/longitude variables must be **Number** (or Whole Number) variables.
- It docks onto objectives and onto Spawn Kerbal and Spawn Vessel nodes, but not onto a node that is itself docked. To give a Spawn Kerbal or Spawn Vessel a random position, connect it straight after Start with an arrow (it still happens on acceptance), then dock the Use Variables onto it.
- For Fly Through, the height above the terrain is worked out at the node's fixed spot.
- If the docked node has nothing the variable could replace, you get a warning.

### Related

[Contract Variable](Nodes-Contract-Setup#contract-variable) · [Repeat for Each](#repeat-for-each) · [Template Walkthroughs: Mun Rescue Expedition](Template-Walkthroughs#mun-rescue-expedition-the-showcase)

---

## Repeat for Each

**Docks onto an objective** to repeat it for each body or biome in a list: orbit each of Kerbin's moons, land on every planet, or collect science in every biome of the Mun. The contract shows one copy of the objective per body or biome, and needs them all. In the `.cfg` this is Contract Configurator's `ITERATOR`.

It can also repeat an objective for each **science subject, Kerbal, vessel, number or experiment situation** in a list, with the objective's settings using the item as `@name` (e.g. a Custom Objective's `biome = @subject.Biome()`), and it can **dock onto a logic group** (All Of, Any Of...) to repeat the whole group (e.g. one same-vessel group per relay, `@idx` picking each relay's name from a list).

| Field | What it does |
|---|---|
| Name | A short name, e.g. `moon`. In *Title for each*, `@moon` is that copy's item. The objective's settings (and those of the objectives in a repeated group) can use it too. Named after one of the objective's own Contract Configurator settings (e.g. `kerbal`, `targetBody`), the repeat sets that setting for each copy. |
| Repeat for each | **Bodies**: the objective's celestial body becomes each body in turn. **Biomes**: its biome becomes each biome in turn (Collect Science, and Landed/Splashed/Flying objectives). **ScienceSubjects**, **Kerbals**, **Vessels**, **Numbers**, **Situations** (experiment situations): each copy gets one item from *Expression*, as `@name`. |
| Bodies | **List** (typed below), **MoonsOf** (the moons of *Of body*), **Planets**, **WithSurface**, **WithAtmosphere**, the player's progress (**Orbited**, **LandedOn**, **OrbitedNotLanded**, **ReachedNotOrbited**, worked out when the contract is offered), or **Expression** |
| Biomes | **AllOf** (every biome of *Of body*), **WithScienceLeft** (the ones with science left when the contract is offered), **KscBiomes** (the KSC's own small biomes), or **Expression** |
| Of body | For MoonsOf and the biome lists: a body or a body variable |
| List (comma separated) | For Bodies = List, e.g. `Mun, Minmus`. Body variables (`@/target`) can be listed too. |
| Expression | For Expression, and the lists other than bodies and biomes: a Contract Configurator list, e.g. `AllBodies().Where(cb => cb.IsPlanet() && cb.HaveReached())`, `@/subjects` (a list variable), `[0, 1, 2]` or `[ SrfLanded, FlyingLow ]` |
| Each copy done by | **AnyVessel**: each copy is its own objective, done by any vessel. **SameVessel**: one vessel must do them all, like a grand tour. (On a logic group, its own *Same vessel for all* decides, so this is hidden there.) |
| Title for each (optional) | The title of each copy, e.g. `Orbit @moon`. Empty: Contract Configurator's own title for the objective, which already names the body (e.g. *Orbit Mun*). |

> **Screenshot Placeholder – `node-repeat-for-each.png`:** A Reach Orbit node with Repeat for Each docked underneath, and the
> pane set to Bodies, MoonsOf, Of body Kerbin, Name `moon`, Title for each `Orbit @moon`.

### Examples

- **Orbit every moon of Kerbin:** Reach Orbit (Vessel Any, body Kerbin as a placeholder) with Repeat for Each docked: Bodies, MoonsOf, Of body Kerbin, Name `moon`, Title for each `Orbit @moon`. The contract lists *Orbit Mun* and *Orbit Minmus*, each done by any vessel.
- **Grand tour in one ship:** Landed Vessel with Repeat for Each: Bodies, List `Mun, Minmus`, Each copy done by SameVessel. One vessel must land on both.
- **Survey every Mun biome:** Collect Science (crew report, landed, body Mun) with Repeat for Each: Biomes, WithScienceLeft, Of body Mun. One objective per biome that still has science left.
- **Science from a list of subjects:** a Custom Objective `CollectScience` with `biome = @subject.Biome()`, `situation = @subject.Situation()` and `experiment = @subject.Experiment()`, and Repeat for Each: ScienceSubjects, Name `subject`, Expression `@/subjects`.
- **Each relay in its own slot:** an All Of (same vessel) holding the relay's objectives, with Repeat for Each docked: Numbers, Name `idx`, Expression `[0, 1, 2]`. Its objectives use `@idx`, e.g. a title `Relay @idx`, or a Custom Objective's `vessel = @/markers.ElementAt(@idx)`.

### Good to know

- The objective keeps its own body (or biome) as a placeholder; the list replaces it on export.
- **Each copy stays done** once done, as in the Mission Builder (unless Objective Options says to keep updating).
- **Rewards:** with AnyVessel, Objective Options rewards are paid **for each copy**. With SameVessel they're paid once, when the vessel has done every copy.
- An objective for a particular vessel (a Contract Vessel or a Vessel variable), one that must hold for a time, or one inside an All Of with *Same vessel for all* is always done by that one vessel; the export report notes this.
- In a chain, Vessel *Any* normally means the vessel from the earlier steps. With AnyVessel, each copy can use any vessel instead, except when the repeated objective is the **first** step about your vessel: later steps need to know which vessel that was.
- If the list is empty when the contract would be offered (e.g. Orbited before the player has orbited anything), the contract isn't offered.
- One Repeat for Each per objective, and for Bodies and Biomes the objective must have exactly one body (or biome) setting. Contract Configurator only repeats objectives, not actions or spawns.
- A repeated same-vessel group's copies are each done by their own vessel, so the export doesn't name that vessel your vessel (unless a later objective needs it, which the report warns about).
- **`@name` inside a repeated group:** Contract Configurator keeps the item in the repeated objective itself, so an objective inside it has to reach up a level (`@../idx`, `@../../idx`...). Just write `@idx`: the export works the levels out.
- If a Bodies or Biomes repeat's objective already uses `@name` in its settings (e.g. `targetBody = @moon` in a Custom Objective), or the repeat is named after the setting (`targetBody`, `biome`), the repeat doesn't change the objective's body or biome: the ITERATOR sets it.

### Related

[Use Variables](#use-variables) · [Contract Variable](Nodes-Contract-Setup#contract-variable) · [Advanced: Variables and Expressions](Advanced-Variables-and-Expressions#repeating-an-objective)
