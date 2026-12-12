**Category: Contract.** Requirements decide **when a contract is offered**. Contract Configurator only offers the contract while all of its requirements are met. Requirement nodes **don't need arrows**: place them anywhere on the canvas.

> **Screenshot Placeholder – `node-requirements-canvas.png`:** A contract with three requirement nodes sitting unconnected
> below the main flow (Requires: Body Milestone, Requires: Tech Researched, Requires: Facility Level), with Mission
> Control's "Requirements" list for the same contract inset.

| Node | Offered only when... |
|---|---|
| [Requires: Body Milestone](#requires-body-milestone) | the player has orbited / landed on / flown by... a body |
| [Requires: Tech Researched](#requires-tech-researched) | a tech node, part, or part module is available |
| [Requires: Can Research](#requires-can-research) | a tech node can be researched next (but isn't yet) |
| [Requires: Contract](#requires-contract) | another contract has been completed, or is active |
| [Requires: Facility Level](#requires-facility-level) | a KSC building is at a given level |
| [Requires: Funds](#requires-funds) / [Reputation](#requires-reputation) / [Science](#requires-science) | the player's funds / reputation / science are in a range |
| [Requires: Astronauts](#requires-astronauts) | the Astronaut Complex has certain Kerbals |
| [Requires: Career Record](#requires-career-record) | a career record has been set (first launch, reach space...) |
| [Requires: Orbital Survey](#requires-orbital-survey) | a body has had an orbital resource survey |
| [Requires: Expansion](#requires-expansion) | the player owns Making History or Breaking Ground |
| [Requires: Vessel Exists](#requires-vessel-exists) | a vessel named by another contract still exists |
| [Requires: Counter](#requires-counter) | a counter shared between contracts has a value |
| [Requires: Expression](#requires-expression) | a Contract Configurator expression is true |
| [Requirement Group](#requirement-group) | all / any / at least N / at most N of its members are met |

SCANsat and RemoteTech add their own requirements; see [SCANsat](Nodes-SCANsat) and [RemoteTech](Nodes-RemoteTech).

---

## Fields every requirement has

| Field | Notes |
|---|---|
| **Custom text (optional)** | Replaces the requirement's line in Mission Control |
| **Part of group (optional)** | The name of a [Requirement Group](#requirement-group). Empty = a normal requirement: it must be met |
| **Check while active** | **Default** (Contract Configurator's choice for that requirement), **KeepChecking** (re-checked after acceptance; the contract **fails** if it stops being met), **OnlyWhenOffered** |
| **Invert** (most requirements) | Offer only when the requirement is **not** met. Not available for Funds, Reputation, Facility Level, Expansion and Counter, as Contract Configurator doesn't allow it there; use the min/max range instead |

**Tip:** leave *Check while active* on Default unless you mean it. **KeepChecking** on a funds requirement, for example, would fail the contract when the player spends money.

---

## Requires: Body Milestone

Offered once the player has reached a milestone at a celestial body.

| Field | Values |
|---|---|
| Milestone | Orbit, Landing, FlyBy, Escape, SplashDown, SurfaceEVA, Rendezvous, Docking, ReturnFromFlyBy, ReturnFromOrbit, ReturnFromSurface, BaseConstruction |
| Celestial body | Any body (or a body variable) |
| Crew | Any, Manned, Unmanned: whether the milestone must have been reached with or without crew |

**Example:** a crewed Mun landing contract that only appears after an uncrewed Mun landing: Milestone `Landing`, Body `Mun`, Crew `Unmanned`.

**Good to know:** FlyBy, ReturnFromFlyBy and ReturnFromSurface can't target Kerbin (the game doesn't record them for the home world). Inverting it ("offer only if the player has **not** landed on the Mun") is a common pattern for "first-time" contracts.

---

## Requires: Tech Researched

Offered once something has been researched.

| Field | Values |
|---|---|
| Check | **TechNode** (a tech tree node, e.g. `basicRocketry`), **PartResearched** (a part's tech, e.g. `mk1pod.v2`), **PartPurchased** (the part has been bought), **PartModule** (any part with a module is researched, e.g. `ModuleDockingNode`), **PartModuleType** (any part of a type is researched: `Antenna`, `Battery`, `Dock`, `Generator`, `Grapple`, `Wheel`), **PartModulePurchased** / **PartModuleTypePurchased** (the same, but the part must also be purchased; matters when Bypass Entry Purchase is off) |
| ID(s) | Comma-separated; all must be met |

**Example:** a docking contract that needs docking ports: Check `PartModule`, ID `ModuleDockingNode`.

### Related

[Requires: Can Research](#requires-can-research) · [Unlock Part / Unlock Tech](Nodes-Actions-and-Effects#unlock-part)

---

## Requires: Can Research

Offered while a tech node (or a part's tech node) **can** be researched: its prerequisites are done, but it isn't researched yet.

| Field | Values |
|---|---|
| Check | **TechNode** or **Part** |
| ID(s) | Tech node IDs or part names, comma-separated |

**Example:** "Prototype test" contracts that lend the player an **Experimental Part** from the next tech node, offered only while that node can be researched.

---

## Requires: Contract

Offered once another contract has been **completed** (optionally a number of times, or a number of days ago), or while another contract is **currently active**.

| Field | Notes |
|---|---|
| Contract must be | **Completed** or **CurrentlyActive** |
| Find contract | **ByName** (internal name) or **ByTag** (any contract with that tag in its Contract Settings) |
| Contract name / tag | E.g. `CB_KerbinStationCore`, or a tag like `munprogram` |
| Times completed (at least / at most) | Completed only |
| Wait after completion (days) | Completed only: a cooldown before this one is offered |

**Example (a chain):** Contract 2 of a series requires Contract 1 Completed, ByName `CB_MunProgram1`.

**Example (one of a family):** give every early Mun contract the tag `mun-early` in Contract Settings. A later contract requires ByTag `mun-early`, Times completed at least `3`.

**Good to know:** a Contract Builder contract's internal name is `CB_` + its title without spaces, as shown in the export window. See [Advanced: Contract Chains](Advanced-Contract-Chains).

---

## Requires: Facility Level

Offered while a KSC facility is within a level range.

| Field | Values |
|---|---|
| Facility | LaunchPad, Runway, VehicleAssemblyBuilding, SpaceplaneHangar, TrackingStation, AstronautComplex, MissionControl, ResearchAndDevelopment, Administration |
| Minimum level (1-3) | Default 2 |
| Maximum level (1-3, 0 = no limit) | |

**Example:** heavy-lift contracts only once the Launch Pad is level 3: Minimum `3`.

---

## Requires: Funds

Offered while the player's funds are within a range: Minimum funds, Maximum funds (0 = no limit). Not invertible.

**Example:** a "rescue our finances" contract only while funds are below 50,000: Minimum `0`, Maximum `50000`.

## Requires: Reputation

Offered while reputation is between a minimum and a maximum (defaults -1000 to 1000). Not invertible.

## Requires: Science

Offered while the player's science is within a range: Minimum science, Maximum (0 = no limit). Invertible.

---

## Requires: Astronauts

Offered when the **Astronaut Complex** (the roster, not a vessel) has a number of Kerbals of a trait and experience.

| Field | Values |
|---|---|
| Trait | Any, Pilot, Engineer, Scientist, Tourist |
| Minimum / Maximum experience level | 0-5 |
| At least this many / At most this many (0 = no limit) | |

**Example:** a long-duration mission that needs a level-3 scientist on the roster: Trait `Scientist`, Minimum experience `3`, At least `1`.

**Don't confuse with:** [Astronauts Hired](Nodes-Kerbals#astronauts-hired), the same check as an *objective*, and [Vessel Has Astronauts](Nodes-Kerbals#vessel-has-astronauts), an *objective* about the crew *on a vessel*.

---

## Requires: Career Record

Offered once a career record has been set: FirstLaunch, ReachSpace, AltitudeRecord (with an altitude in metres), Spacewalk, RunwayLanding, KSCLanding, FirstCrewToSurvive.

**Example:** early-career "test flight" contracts: Record `FirstLaunch`, **Invert** on (offered only before the first launch).

---

## Requires: Orbital Survey

Offered once an orbital resource survey of a body has been performed. Pairs with the [Orbital Survey](Nodes-Location-and-Orbit#orbital-survey) objective: survey first, then mine.

---

## Requires: Expansion

Offered only if the player owns **MakingHistory** or **BreakingGround**. Useful when a contract needs that expansion's parts.

---

## Requires: Vessel Exists

Offered only while a vessel **stored by another contract** still exists. Vessel key = that contract's vessel name (a [Contract Vessel](Nodes-Contract-Setup#contract-vessel) name, e.g. `Kerbin Station`).

You rarely need this node directly: a Contract Vessel set to *Identified by an earlier contract* adds this requirement automatically.

---

## Requires: Counter

Offered while a **counter** shared between all contracts has a certain value. Counters are changed by [Change Counter](Nodes-Actions-and-Effects#change-counter) and start at 0.

| Field | Values |
|---|---|
| Counter name | Letters, digits and `_` |
| Must be | AtLeast, AtMost, Exactly, Below, Above |
| Value | |

**Example:** *Weather Satellite* adds 1 to `weatherSatellites` each time it's completed and requires the counter **Below 3**; *Weather Network Bonus* requires it **AtLeast 3**. See the walkthrough in [Template Walkthroughs](Template-Walkthroughs#weather-satellite-and-weather-network-bonus-counters).

---

## Requires: Expression

Offered while a **Contract Configurator expression** is true. It's the most flexible requirement, and can use contract variables (`@/name`) and counters (`$name`).

| Field | Notes |
|---|---|
| Expression (true / false) | E.g. `HomeWorld().HaveLandedOn()` or `$stationsBuilt >= 2 && @/target.HasAtmosphere()` |

If you don't set Custom text, Mission Control shows "Special conditions are met". Give it a real description.

See [Advanced: Variables and Expressions](Advanced-Variables-and-Expressions) for useful expressions.

---

## Requirement Group

Combines requirements with logic. Name the group, then type that name into the **Part of group** field of each member.

| Field | Values |
|---|---|
| Group name | E.g. `Group1` |
| Met when | **AllOf**, **AnyOf**, **AtLeast**, **AtMost** |
| Count | For AtLeast / AtMost |
| Invert | AllOf / AnyOf only |

Groups can be members of other groups (nested). Requirements and groups that aren't in a group must all be met, as usual.

**Example:** offered if the player has **either** landed on the Mun **or** landed on Minmus:

1. Requirement Group `EitherMoon`, Met when `AnyOf`.
2. Requires: Body Milestone (Landing, Mun), Part of group `EitherMoon`.
3. Requires: Body Milestone (Landing, Minmus), Part of group `EitherMoon`.

> **Screenshot Placeholder – `node-requirement-group.png`:** The EitherMoon example: a Requirement Group and two Body
> Milestone requirements with "Part of group: EitherMoon" visible in the pane.

**Errors you might see:** a member naming a group that doesn't exist; two groups with the same name; a group with no members; groups nested in a loop.
