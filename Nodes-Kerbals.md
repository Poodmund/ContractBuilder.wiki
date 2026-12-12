Objectives about **crew and passengers**. **Category: Kerbal.** Nodes marked *(CB)* are added by the Contract Builder.

Kerbal *actions* (Spawn Kerbal, Award Experience, Change Kerbal Type, Remove Kerbal) are on [Actions and Effects](Nodes-Actions-and-Effects).

| Node | In one line |
|---|---|
| [Crew Count](#crew-count) | The vessel has more or fewer crew than a number |
| [Vessel Has Astronauts](#vessel-has-astronauts) *(CB)* | The vessel carries Kerbals of a trait and experience level, or named Kerbals |
| [Astronauts Hired](#astronauts-hired) *(CB)* | The Astronaut Complex has Kerbals of a trait and experience level |
| [Carry Passengers](#carry-passengers) *(CB)* | Take tourists (or crew) the contract creates somewhere |
| [Recover Passengers](#recover-passengers) *(CB)* | A Carry Passengers node's passengers are recovered at home |
| [Kerbal Recovery](#kerbal-recovery) | A specific Kerbal is recovered at home |
| [Kerbal Killed](#kerbal-killed) | Fail the contract if a Kerbal dies |

**Named Kerbals:** Kerbal Recovery, Kerbal Killed and Spawn Kerbal pick Kerbals from the **Contract Kerbals** roster on the Start node. Add your contract's characters there first.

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
| Specific Kerbals aboard | Optional. Names separated by commas, e.g. `Jebediah Kerman, Valentina Kerman`: all must be aboard. When used, the trait, experience and count fields are ignored (Contract Configurator can't combine them; export warns) |
| Kerbals that don't count | Optional. Names separated by commas: these Kerbals aren't counted, e.g. the pilot who flies the tourists |

**Examples:**

- "A scientist aboard": Trait Scientist, at least 1.
- "At most 2 crew, leaving a seat free": Trait Any, at least 1, at most 2.
- "Uncrewed": at least 0, at most 0.
- "Take Bill and Bob to the Mun": Specific Kerbals aboard `Bill Kerman, Bob Kerman`, before the Mun objective.
- "Two scientists, not counting Bob": Trait Scientist, at least 2, Kerbals that don't count `Bob Kerman`.

Names must match exactly. Kerbals the contract spawns (Spawn Kerbal) can be named too.

**Good to know: who counts.** With an **at most** limit, only *crew* are counted, not tourists or Kerbals being rescued. With only an **at least**, everyone aboard counts. The *Mun Rescue Expedition* template uses both: "at most 2" at launch (Jedmund isn't aboard yet), then "at least 3" after picking Jedmund up.

**Don't confuse with:** [Astronauts Hired](#astronauts-hired) and [Requires: Astronauts](Nodes-Requirements#requires-astronauts), which are about the Astronaut Complex roster.

---

## Astronauts Hired

*(CB)* An **objective** about the **Astronaut Complex**: it has a number of Kerbals of a trait and experience level, wherever they are. Not about a vessel, so there's no vessel picker. Good for "hire a scientist" or "train a level 3 pilot" contracts.

| Field | Notes |
|---|---|
| Trait | Any, Pilot, Engineer, Scientist, Tourist |
| Minimum / Maximum experience level (0-5) | |
| At least this many | 1 or more |
| At most this many (0 = no limit) | |

**Example:** "Have three engineers on the books": Trait Engineer, at least 3.

**Don't confuse with:** [Requires: Astronauts](Nodes-Requirements#requires-astronauts) (same check, but decides whether the contract is *offered*) and [Vessel Has Astronauts](#vessel-has-astronauts) (Kerbals *on a vessel*).

---

## Carry Passengers

*(CB)* When the contract is **accepted**, passengers are added to the Astronaut Complex. The objective is met when they're **all aboard** the vessel. Combine it with where to take them.

| Field | Default | Notes |
|---|---|---|
| Number of passengers | 2 | A whole number. For tourists with no trait or names, also an expression, e.g. `Random(1, 4)` or `@/touristCount` |
| Passenger type | Tourist | Tourist, Crew (they can fly), Applicant or Unowned |
| Trait | Any | |
| Names (optional) | | Comma-separated; empty = random names. One passenger per name |
| Kerbals from a variable (optional) | | A Kerbal variable (or a list of Kerbals in Custom Config `DATA`), e.g. `@/tourists`: its Kerbals are the passengers, instead of the number, trait and names (which are hidden while it's set) |
| Remove them afterwards | on | They leave the roster when the contract ends |

**Example:** *First Tourist Orbit*: an All Of (same vessel) with three branches (Carry Passengers: 1 tourist; Vessel Has Astronauts: a pilot; Reach Orbit: Kerbin, periapsis above 75 km), joining at Return Home.

**Good to know:**

- Only one Carry Passengers node per contract can have an expression as its number: Contract Configurator finds each node's passengers by their position in its list of spawned Kerbals, and an expression leaves the positions after it unknown.
- Use [Recover Passengers](#recover-passengers) to require bringing them home.

> **Screenshot Placeholder – `node-carry-passengers.png`:** Mission Control showing a tourism contract made with Carry
> Passengers, listing the passengers' names.

---

## Recover Passengers

*(CB)* The passengers of a **Carry Passengers** node are **recovered** at home: in a recovered vessel, or walking back into the Astronaut Complex.

| Field | Notes |
|---|---|
| Passengers of | The Carry Passengers node whose passengers must be recovered |

**Example:** a tourist tour: Carry Passengers (3 tourists) and SOI Reached (Mun) with the same vessel, then Recover Passengers.

---

## Kerbal Recovery

*Stock.* A **specific** Kerbal is recovered at home. It needs a named Kerbal; "any Kerbal" can't be exported.

**Example:** *Rescue from Kerbin Orbit*: Spawn Kerbal "Lodrin Kerman" (stranded in orbit) → Kerbal Recovery "Lodrin Kerman".

**Good to know:** a **stranded** Kerbal (Spawn Kerbal with *Stranded* ticked) joins the player's crew once recovered.

---

## Kerbal Killed

*Stock.* Only works as a **failure condition**: connect it from the Start node and mark it as a **Fail** end node. "If this Kerbal dies, the contract fails."

**Example:** *Mun Rescue Expedition*: Start → Kerbal Killed (Jedmund Kerman), Fail.

**Good to know:** failure conditions apply **from acceptance**, even if you draw them from a later step.
