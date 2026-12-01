# Advanced: Variables and Expressions

Stock contracts feel fresh because they pick a **different body, biome or place** each time. Contract Builder
contracts can do the same with **Contract Variables**, and react to the career so far with **expressions** and
**counters**.

**Contents:** [How variables work](#how-variables-work) · [Where variables can be used](#where-variables-can-be-used) ·
[Choosing values](#choosing-values) · [Repeat values and missing values](#repeat-values-and-missing-values) ·
[Generic titles](#generic-titles) · [Random positions](#random-positions) · [Counters](#counters) ·
[Expression recipes](#expression-recipes) · [Limits](#limits) · [Debugging](#debugging)

---

## How variables work

A Contract Variable is worked out by Contract Configurator **when it offers the contract**, and stays fixed for that
offer (and the accepted contract). Two offers can get two different values.

```
Contract Variable "target" = a body orbited but not landed on
        │  (picked when offered: say, Duna)
        ▼
Title "Uncharted Landing: @/target"  →  "Uncharted Landing: Duna"
Landed Vessel + Use Variables(body = @/target)  →  "Land on Duna"
Contract Settings target body = @/target  →  rewards scaled for Duna
```

In the exported config, each variable is a `DATA` node (or `DATA_EXPAND` for *One contract each*); everything that
uses it refers to `@/name`. See [Under the Hood](Advanced-Under-the-Hood).

---

## Where variables can be used

| Where | How |
|---|---|
| **Texts**: title, description, synopsis, notes, completion message, Objective Options texts | Type `@/name` |
| **Body dropdowns** in Contract Builder nodes (Reach Orbit, requirements, Contract Settings' target body...) | Pick **Variable: name** from the list |
| **Stock nodes** (Landed, Orbit, SOI Reached, Science Experiment...) | Dock **Use Variables** with the body or biome variable |
| **Positions** on Go To, Fly Through, landed Spawn Kerbal | Dock **Use Variables** with latitude/longitude Number variables |
| **Other variables** (Expression mode) | `@/name` inside the expression. Variables are worked out in dependency order; loops are an error |
| **Requires: Expression** | `@/name` inside the expression |

Numeric settings on objectives (altitudes, amounts, rewards) can't use variables in the editor.

---

## Choosing values

| Mode | Use for | Example |
|---|---|---|
| **Preset** (Body) | Progress-based bodies | OrbitedNotLanded, ReachedNotOrbited, NextUnreached, AnyOrbited, AnyLandedOn, AnyWithSurface, AnyWithAtmosphere, HomeMoon, HomeWorld |
| **Preset** (Biome) | Biomes on a body | WithScienceLeft, Any, KscBiome |
| **OneOf** | A random pick from your list | `Mun, Minmus, Ike` |
| **OneContractEach** | One contract per value | `Mun, Minmus` → two contracts |
| **Range** | A random number | `-1` to `5` |
| **Fixed** | A constant you want to name | `25000` |
| **Expression** | Anything else | see [recipes](#expression-recipes) |

**What the body presets mean** (all from the player's progress at offer time):

| Preset | Picks |
|---|---|
| OrbitedNotLanded | A body with a surface the player has orbited but not landed on |
| ReachedNotOrbited | A body (not the Sun) reached but not yet orbited |
| NextUnreached | The next unreached body in a logical progression |
| AnyOrbited / AnyLandedOn | Any body orbited / landed on |
| AnyWithSurface / AnyWithAtmosphere | Any body with a surface / an atmosphere |
| HomeMoon | A moon of the home world |
| HomeWorld | The home world |

**OneOf or OneContractEach?** OneOf makes **one** contract whose body varies between offers. OneContractEach makes
**several** contracts at once, each with its own value, named `CB_<Name>.<value>`, offered and completed separately.
Use OneContractEach for "a contract for each moon" and OneOf for "a contract about some moon".

---

## Repeat values and missing values

**Repeat values** stops the same value coming up again:

| Setting | Effect |
|---|---|
| None | Values may repeat |
| NotWhileActive | Not the same value as a copy of this contract that's currently offered or active |
| NeverRepeat | Never a value used before by this contract |

With a **repeatable** contract, NotWhileActive gives "one body at a time"; NeverRepeat gives "each body once".

With Repeat values set, presets and *OneOf* lists are exported with Contract Configurator's `SelectUnique()` instead
of `Random()`, so it picks among the values not used yet rather than picking at random and then rejecting a repeat.
If you write your own **Expression** for a variable with Repeat values set, end it with `.SelectUnique()` rather than
`.Random()` for the same reason.

**No value:** if a variable can't find a value (no body left that's orbited-but-not-landed), the contract **isn't
offered**. Fill in **Requirement text** to make this visible in Mission Control as a requirement (e.g. "There is a
body you have orbited but not landed on").

---

## Generic titles

Contract Configurator shows contracts in some places before their variables are worked out, so a title or description
that uses `@/name` also needs a **generic** version without it. The export makes one for you, replacing each `@/name`
with the variable's **Wording when unknown** (default "a celestial body", "a biome", "a set amount", "a set value"):

```
Title:          Uncharted Landing: @/target
Generic title:  Uncharted Landing: an uncharted world
```

You can write your own in Contract Settings (*Generic title* / *Generic description*). They must be plain text: no
`@/`. *One contract each* variables are fixed per contract, so they don't need this.

---

## Random positions

Number variables with **Range** + **Use Variables** on Go To / Fly Through / Spawn Kerbal give "somewhere near here":

1. Pick the centre on the map (e.g. 2° N, 25° E on the Mun) and place the Go To there.
2. Add Number variables `siteLat` (Range centre-3 to centre+3) and `siteLon` (likewise).
3. Dock Use Variables onto the Go To: Latitude `@/siteLat`, Longitude `@/siteLon`.

**How far is a degree?** One degree of latitude is (2π × radius) / 360:

| Body | 1° ≈ |
|---|---|
| Kerbin | 10.5 km |
| Mun | 3.5 km |
| Minmus | 1.0 km |
| Duna | 5.6 km |
| Eve | 12.2 km |

(Longitude degrees shrink towards the poles; near the equator they're the same.)

**Share a position** between nodes by using the same variables: *Mun Rescue Expedition* puts the stranded Kerbal and
the "Reach Jedmund" waypoint at the same random spot.

**Watch out:** a random spot can land in water, a crater or on a cliff. Keep ranges modest, and avoid centres near
coasts unless water is fine. Visit Location's *RandomOnBody* / *NearKnownPlace* is an alternative where Contract
Configurator picks the spot (with an *Allow spots on water* option).

---

## Counters

Counters are named numbers that **every contract** can read and change, saved with the game, starting at 0.

| Node | Does |
|---|---|
| [Change Counter](Nodes-Actions-and-Effects#change-counter) | Add, subtract or set, at acceptance, after an objective, on success or on failure |
| [Requires: Counter](Nodes-Requirements#requires-counter) | Offer while the counter is at least / at most / exactly / below / above a value |
| [Requires: Expression](Nodes-Requirements#requires-expression) | Combine counters with anything: `$weatherSatellites >= 3 && $munRescues == 0` |

In expressions (and texts), a counter is written `$name`.

**Ideas:**

- **Unlock a finale:** each of five contracts adds 1 to `munProgram`; the finale requires `munProgram` at least 5.
- **Escalating difficulty:** a repeatable contract adds 1 each time; separate "harder" versions require 3+ and 6+.
- **Penalty memory:** Change Counter on a **Fail** end (`stationsLost` +1); a cautious agency's contracts require
  `stationsLost` below 2.
- **Mutually exclusive paths:** contract A sets `route` to 1, contract B sets it to 2; follow-ups require `route`
  exactly 1 or 2.

---

## Expression recipes

Expressions use Contract Configurator's expression language. A few building blocks:

| Expression | Means |
|---|---|
| `HomeWorld()`, `Sun()`, `CelestialBody("Duna")` | A specific body |
| `AllBodies()`, `ReachedBodies()`, `OrbitedBodies()`, `LandedBodies()` | Lists of bodies |
| `NextUnreachedBodies(2)` | The next 2 unreached bodies |
| `b.HasAtmosphere()`, `b.HasOcean()`, `b.HasSurface()`, `b.IsMoon()`, `b.IsPlanet()` | Body properties |
| `b.HaveReached()`, `b.HaveOrbited()`, `b.HaveLandedOn()` | Player progress at a body |
| `b.Children()`, `b.Parent()`, `b.Biomes()` | Related bodies and biomes |
| `list.Where(b => ...)`, `list.Random()`, `list.Count()`, `list.Contains(x)` | Working with lists |
| `Random(10, 20)` | A random number |
| `[ Mun, Minmus ]` | A list you write |
| `&&`, `\|\|`, `!`, `== != < <= > >=`, `cond ? a : b` | Logic and comparisons |

**Variable expressions** (Contract Variable, Value: Expression):

| Variable | Expression |
|---|---|
| A moon of the home world not yet landed on | `HomeWorld().Children().Where(m => !m.HaveLandedOn()).Random()` |
| A planet with an ocean, other than home | `AllBodies().Where(b => b.HasOcean() && !b.IsHomeWorld()).Random()` |
| A body landed on, other than home | `LandedBodies().Where(b => !b.IsHomeWorld()).Random()` |
| A biome of the target with science left | `@/target.Biomes().Where(bi => bi.RemainingScience() > 0).Random()` |
| A random altitude in metres | `Random(80000, 150000)` |

**Requirement expressions** (Requires: Expression):

| Offer when... | Expression |
|---|---|
| The player has landed on at least 3 bodies | `LandedBodies().Count() >= 3` |
| At least 4 planets have been reached | `Sun().Children().Where(p => p.HaveReached()).Count() >= 4` |
| Duna has been orbited and the counter is set | `CelestialBody("Duna").HaveOrbited() && $dunaProgram >= 1` |
| The target has an atmosphere | `@/target.HasAtmosphere()` |
| Some moon of the home world is still unvisited | `HomeWorld().Children().Where(m => !m.HaveReached()).Count() > 0` |

Always give **Requires: Expression** a *Custom text*, or the player sees "Special conditions are met".

Full reference: Contract Configurator's wiki, *Expressions* and the type pages (*CelestialBody Type*, *Biome Type*,
*List Type*): <https://github.com/jrossignol/ContractConfigurator/wiki/Expressions>.

---

## Limits

- **Orbit Slot** needs a fixed body (its orbit is worked out from the body's size at export).
- The export can't check a variable body's atmosphere or ocean, so "Flying" or "Splashed" on a variable body is left
  for Contract Configurator, and an objective that's impossible on the picked body can never be completed. Use a
  preset like AnyWithAtmosphere, or a Where() clause, to keep the choices sensible.
- **Fly Through** with variable positions keeps the height above the terrain worked out at the node's fixed spot.
- Expressions are checked by Contract Configurator, not by the export. A typo shows up as a load error in the Alt+F10
  window.

---

## Debugging

1. **Export report:** notes how each variable was exported and which generic texts were made.
2. **The `.cfg`:** look for the `DATA` nodes near the top of the contract; that's exactly what Contract Configurator
   evaluates.
3. **Alt+F10:** a contract with a bad expression fails to load and shows the error. A contract that loads but isn't
   offered is often a variable with no value; give it *Requirement text* so it shows up as an unmet requirement.

**Related:** [Contract Variable](Nodes-Contract-Setup#contract-variable),
[Use Variables](Nodes-Contract-Setup#use-variables),
[Uncharted Landing walkthrough](Template-Walkthroughs#uncharted-landing-variables)
