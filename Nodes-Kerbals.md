# Kerbal Nodes

Objectives about **crew and passengers**. **Category: Kerbal.** Nodes marked *(CB)* are added by the Contract
Builder.

Kerbal *actions* (Spawn Kerbal, Award Experience, Change Kerbal Type, Remove Kerbal) are on
[Actions and Effects](Nodes-Actions-and-Effects).

| Node | In one line |
|---|---|
| [Crew Count](#crew-count) | The vessel has more or fewer crew than a number |
| [Vessel Has Astronauts](#vessel-has-astronauts) *(CB)* | The vessel carries Kerbals of a trait and experience level |
| [Carry Passengers](#carry-passengers) *(CB)* | Take tourists (or crew) the contract creates somewhere |
| [Kerbal Recovery](#kerbal-recovery) | A specific Kerbal is recovered at home |
| [Kerbal Killed](#kerbal-killed) | Fail the contract if a Kerbal dies |

**Named Kerbals:** Kerbal Recovery, Kerbal Killed and Spawn Kerbal pick Kerbals from the **Contract Kerbals**
roster on the Start node. Add your contract's characters there first.

---

## Crew Count

*Stock.* The vessel has more than, fewer than, or at least a number of crew, optionally of a trait.

**Example:** "A crew of at least 3": Crew Count greater than or equal to 3.

**Related:** Vessel Has Astronauts gives finer control (trait, experience, min and max).

---

## Vessel Has Astronauts

*(CB)* The **vessel** carries a number of Kerbals of a trait and experience level.

| Field | Notes |
|---|---|
| Trait | Any, Pilot, Engineer, Scientist, Tourist |
| Minimum / Maximum experience level (0-5) | |
| At least this many | |
| At most this many (0 = no limit) | **At least 0 and at most 0 = no crew at all** (an uncrewed probe) |

**Examples:**

- "A scientist aboard": Trait Scientist, at least 1.
- "At most 2 crew, leaving a seat free": Trait Any, at least 1, at most 2.
- "Uncrewed": at least 0, at most 0.

**Good to know: who counts.** With an **at most** limit, only *crew* are counted, not tourists or Kerbals being
rescued. With only an **at least**, everyone aboard counts. The *Mun Rescue Expedition* template uses both:
"at most 2" at launch (Jedmund isn't aboard yet), then "at least 3" after picking Jedmund up.

**Don't confuse with:** [Requires: Astronauts](Nodes-Requirements#requires-astronauts), a *requirement* about the
Astronaut Complex roster.

---

## Carry Passengers

*(CB)* When the contract is **accepted**, passengers are added to the Astronaut Complex. The objective is met when
they're **all aboard** the vessel. Combine it with where to take them.

| Field | Default | Notes |
|---|---|---|
| Number of passengers | 2 | |
| Passenger type | Tourist | Tourist or Crew |
| Trait | Any | |
| Names (optional) | | Comma-separated; empty = random names |
| Remove them afterwards | on | They leave the roster when the contract ends |

**Example:** *First Tourist Orbit*: an All Of (same vessel) with three branches (Carry Passengers: 1 tourist; Vessel
Has Astronauts: a pilot; Reach Orbit: Kerbin, periapsis above 75 km), joining at Return Home.

> 📷 **Screenshot – `node-carry-passengers.png`:** Mission Control showing a tourism contract made with Carry
> Passengers, listing the passengers' names.

---

## Kerbal Recovery

*Stock.* A **specific** Kerbal is recovered at home. It needs a named Kerbal; "any Kerbal" can't be exported.

**Example:** *Rescue from Kerbin Orbit*: Spawn Kerbal "Lodrin Kerman" (stranded in orbit) → Kerbal Recovery "Lodrin
Kerman".

**Good to know:** a **stranded** Kerbal (Spawn Kerbal with *Stranded* ticked) joins the player's crew once
recovered.

---

## Kerbal Killed

*Stock.* Only works as a **failure condition**: connect it from the Start node and mark it as a **Fail** end node.
"If this Kerbal dies, the contract fails."

**Example:** *Mun Rescue Expedition*: Start → Kerbal Killed (Jedmund Kerman), Fail.

**Good to know:** failure conditions apply **from acceptance**, even if you draw them from a later step.
