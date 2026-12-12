Good contracts have stakes: a deadline, a Kerbal who must survive, a rule not to break. This page covers every way a Contract Builder contract can **fail**, every way to work with **time**, and how to express "**don't** do this".

**Contents:**

- [Ways a contract can fail](#ways-a-contract-can-fail)
- [Deadlines](#deadlines)
- [Failure branches](#failure-branches)
- [Limits: "don't do this"](#limits-dont-do-this)
- [Waiting](#waiting)
- [Holding a condition for a time](#holding-a-condition-for-a-time)
- [Requirements that keep checking](#requirements-that-keep-checking)
- [Penalties](#penalties)
- [Choosing the right tool](#choosing-the-right-tool)

---

## Ways a contract can fail

| Cause | Set up with |
|---|---|
| Out of time | Contract Settings **Deadline**, a **Countdown**, or a time test on a Fail branch |
| A Kerbal dies | Start → **Kerbal Killed** → Fail |
| A vessel is destroyed | Start → **Vessel Lost (Fail)** → Fail |
| The player does something forbidden | **At Most N** (0 = never), **No Staging** |
| A requirement stops being met | *Check while active: KeepChecking* on a requirement |
| The player cancels it | Contract Settings *Can be cancelled* (on by default) |

Failure costs the **penalty** from Contract Settings (funds and reputation), and runs anything placed on the Fail path (messages, Change Counter...).

---

## Deadlines

**Contract Settings → Deadline (days):** the simple "complete within N days of accepting". Shown in Mission Control before the player accepts. Use it for most contracts.

**Countdown** node (Utility), left **unconnected**: a timer shown as an objective.

| Field | Default | Notes |
|---|---|---|
| Time limit (days) | 10 | |
| Starts | ContractAccepted | **NextLaunch**: from the player's next launch, so time spent building doesn't count |

**Examples:**

- "Reach orbit within 1 day of your next launch": Countdown 1 day, NextLaunch, plus a Reach Orbit objective.
- *Coast Guard Rescue* uses a 1-day **Deadline**: the pilot won't last long in the water.

When time runs out, a Countdown always fails the contract. (Earlier versions had an option to fail only the countdown itself; it was removed because an expired countdown can never be completed, so the contract got stuck.)

**Game days:** times in the Contract Builder are game days (6 hours each with the default Kerbin calendar).

---

## Failure branches

A branch from **Start** to a node marked as a **Fail** end becomes a **failure condition** that applies to the whole contract, from acceptance:

```
Start ──► Kerbal Killed (Jedmund Kerman) ──► [Fail end]
Start ──► Vessel Lost (Fail) (Kerbin Station) ──► Message "The station is lost" ──► [Fail end]
Start ──► Time Since Accepted (> 30 days) ──► [Fail end]
```

**Rules:**

- The branch's first node holds **exactly one** test.
- After it, only **action** nodes (messages, Change Counter, Change Funds to add a penalty...), leading to the Fail end.
- Failure tests: **Kerbal Killed**, **Vessel Lost (Fail)**, **time** tests (Time Since Accepted, Time Since Node) with *greater than*, and **any other objective**: the contract fails if it's ever completed ("Start → Landed Vessel (Kerbin) → Fail": don't land on Kerbin). Always True, Mission Clock and Countdown can't be used (they're met straight away, or are timers of their own).

**Actions on a Fail branch** (a message, Change Funds as a penalty...) happen only when **that** failure happens, so "Jeb died" and "Out of time" branches can each show their own message.

**Watching a vessel:** Vessel Lost (Fail) watches a **specific** vessel: one the contract spawns, a Contract Vessel or "your vessel" identified by an objective, or a vessel from an earlier contract. It counts once that vessel is identified (e.g. by the first objective flown with it). A vessel no objective identifies is an error (*"no objective identifies it"*).

**Text and settings:** dock **Objective Options** onto the branch's first node to give the failure condition its own text (e.g. "without destroying your aircraft"), hide it, or set Contract Configurator values it has no field for, e.g. `vessel = @/craft` on Kerbal Killed (only Kerbals who were aboard that vessel count) or `countMax = 2`.

**A failure branch from a later node** still applies from acceptance (the export notes this, and warns for other objectives: if it could already happen before that node, e.g. on the launch pad, the contract fails straight away), except time tests: **Time Since Node** on a Fail branch starts its clock when *its* node completes. That gives "after landing, you have 3 days to get home":

```
Start ──► Land on the Mun ──► Return Home
                │
                └──► Time Since Node (Land on the Mun, > 3 days) ──► [Fail end]
```

> **Screenshot Placeholder – `adv-failure-branch.png`:** A graph with a Kerbal Killed → Fail branch from Start, and a Time
> Since Node → Fail branch hanging off a landing, both Fail end nodes visible.

---

## Limits: "don't do this"

**None Of** (Utility) turns objectives into **rules**: completing any of its branches, by any vessel, at any time, fails the contract. **At Most N** is a **limit**: completing more than N of its branches fails the contract.

```
Start ──► None Of ──── Landed Vessel: Minmus ──► Land on the Mun ──► Return Home
```

"Land on the Mun, and don't touch Minmus while this contract is running." None Of counts as done at once, so the contract carries straight on to its join (here, Land on the Mun).

**Limits count every vessel, all the time.** Any craft landing on Minmus, even one on another mission, would fail this contract. Keep limits specific enough that the player won't break them by accident, and say what they are in the description.

**Examples:**

- "Keep the Mun's Twin Craters pristine": None Of with Landed Vessel in that biome.
- "Never go faster than 300 m/s": an unconnected **Flight Conditions** with Max speed `300` and **Fail the contract if not met** on (the conditions must hold from acceptance).
- "Visit no more than two of these sites": At Most 2 with several Visit Location branches.

**No Staging** (Vessel): the vessel must not stage. *Staging fails the contract* on (default) or off (only this objective fails).

**Not That Vessel**, **New Vessel**: not limits on behaviour, but they rule out unwanted craft ("not the station", "not something launched before the contract").

---

## Waiting

**Time Since Node** and **Time Since Accepted** with *greater than* make the contract **wait**:

```
Orbit Kerbin ──► Time Since Node (Orbit Kerbin, > 2 days) ──► Crew Report in Space
```

They only wait: nothing else is checked during the wait. Time passes in the background (Space Center, other vessels, time warp all count).

The node's time is stored as a fixed number of seconds. For a wait in days or years that follows the game's calendar (Kerbin or Earth time), dock **Objective Options** onto it and type the time in **Timer: duration**, e.g. `2d` or `1y`.

---

## Holding a condition for a time

"Stay in orbit for 30 days" needs a condition to stay true for the whole time, restarting if it breaks.

- **Kerbalism: Crewed Stay** does exactly this for crewed vessels: a crew of at least N in orbit of (or landed on, or near) a body for N days without a break. It needs Kerbalism.
- Without Kerbalism, the Contract Builder has no general "hold for N days" objective. Approximations: a **Time Since Node** after the objective (waits, but doesn't enforce), or a **failure branch** that watches for the thing that would break it (e.g. the vessel being destroyed).

---

## Requirements that keep checking

Each requirement has **Check while active**:

| Setting | Effect |
|---|---|
| Default | Contract Configurator's choice: most requirements are only checked while the contract is on offer; a few (Requires: Contract, Tech Researched, Can Research, Facility Level) keep being checked |
| KeepChecking | Checked after acceptance too: if it stops being met, **the contract fails** |
| OnlyWhenOffered | Only checked while on offer |

**Use KeepChecking for** "while X is true": "only while the station exists" (Requires: Vessel Exists), "only while Duna is unmapped". **Avoid it for** funds, reputation or science: spending money would fail the contract.

---

## Penalties

| Where | What |
|---|---|
| Contract Settings: Penalty funds / reputation | Lost when the contract fails or is cancelled |
| Objective Options: failure funds / reputation | Lost when that objective fails |
| Change Funds (subtract) on a Fail path | Added to the contract's failure penalty |
| Change Counter on a Fail path | Remember failures for other contracts (e.g. `stationsLost`) |

Contract Configurator scales funds and reputation by difficulty and target body, like rewards.

---

## Choosing the right tool

| You want... | Use |
|---|---|
| "Within N days" | Contract Settings Deadline |
| "Within N days of launching" | Countdown, Starts NextLaunch |
| "N days after X, do Y" | X → Time Since Node (> N) → Y |
| "Once X is done, Y within N days" | Time Since Node (X, > N) on a Fail branch hanging off X |
| "Don't let Jeb die" | Start → Kerbal Killed (Jeb) → Fail |
| "Don't lose the station" | Start → Vessel Lost (Fail) (station) → Fail |
| "Never do X" | None Of with X as a branch, or Start → X → Fail |
| "Always stay below/above..." | Unconnected Flight Conditions with Fail the contract if not met |
| "Single stage" | No Staging |
| "Stay N days" | Kerbalism: Crewed Stay (with Kerbalism) |
| "Only while X is true" | A requirement with KeepChecking |

### Related

[Logic, Flow and Timing](Nodes-Logic-and-Flow) · [Core Concepts: End nodes](Core-Concepts#end-nodes-success-and-failure)
