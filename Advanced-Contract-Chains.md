# Advanced: Contract Chains and Progression

One contract is a mission. Several contracts that unlock each other are a **programme**: a storyline, a space station
that grows, a network that gets bigger. This page covers the tools for linking contracts and the patterns that use
them.

**Contents:** [The tools](#the-tools) · [Internal names](#internal-names-and-why-titles-matter) ·
[Pattern: a linear story](#pattern-a-linear-story) · [Pattern: a family of contracts](#pattern-a-family-of-contracts) ·
[Pattern: counting achievements](#pattern-counting-achievements) ·
[Pattern: a vessel that lives on](#pattern-a-vessel-that-lives-on) · [Pattern: branching story](#pattern-branching-story) ·
[Groups and pacing](#groups-and-pacing) · [Story contracts](#story-contracts) · [Testing a chain](#testing-a-chain)

---

## The tools

| Tool | Links contracts by... | Best for |
|---|---|---|
| [Requires: Contract](Nodes-Requirements#requires-contract) (ByName) | "Contract X completed (n times, d days ago)" or "currently active" | Strict sequences |
| [Requires: Contract](Nodes-Requirements#requires-contract) (ByTag) | Any contract with a tag | Families, "any 3 of these" |
| [Change Counter](Nodes-Actions-and-Effects#change-counter) + [Requires: Counter](Nodes-Requirements#requires-counter) | A number any contract can change | Tallies, stages, flags |
| [Contract Vessel](Nodes-Contract-Setup#contract-vessel) *(An earlier contract)* | A vessel another contract named | Stations, bases, networks |
| [Requires: Expression](Nodes-Requirements#requires-expression) | Anything | Complex conditions |
| [Contract Group](Nodes-Contract-Setup#contract-group) | Shared limits | Pacing a whole programme |
| Career requirements (Body Milestone, Tech, Facility Level...) | The player's progress | Gating by ability |

---

## Internal names (and why titles matter)

Every exported contract has an internal name, `CB_` + the title without spaces or punctuation:
"Mun Program 1: First Steps" becomes `CB_MunProgram1FirstSteps`. The export window shows it. **Requires: Contract**
(ByName) uses this name, so:

- Set your titles before building the chain, and don't change them afterwards.
- With *One contract each* variables, each contract is `CB_<Name>.<value>`.
- To link by something you can change freely, use a **tag** (Contract Settings → Tag) and ByTag instead.

---

## Pattern: a linear story

```
CB_MunProgram1  ──►  CB_MunProgram2  ──►  CB_MunProgram3
(orbit the Mun)      (land on the Mun)    (build a base)
```

Each contract after the first has **Requires: Contract** → Completed, ByName, the previous contract. Add
*Wait after completion* (e.g. 10 days) for breathing room between chapters.

> 📷 **Screenshot – `adv-chain-requires-contract.png`:** The Requires: Contract pane in contract 2, set to Completed,
> ByName, `CB_MunProgram1`, Wait after completion 10.

**Tip:** put the chapter number in the title ("Mun Program 2: Boots on the Ground") so the internal names sort and
read clearly.

---

## Pattern: a family of contracts

Give several contracts the same **tag** (e.g. `relay`) in Contract Settings. Then:

- **"After any 3 relay contracts":** Requires: Contract → Completed, ByTag `relay`, Times completed at least 3.
- **"Only one relay contract at a time":** put them in one [Contract Group](#groups-and-pacing) with *Max. at
  once* 1. (An inverted "CurrentlyActive, ByTag relay" requirement would also match the contract itself once it's
  accepted, and Contract Configurator keeps checking contract requirements on active contracts.)

Tags also work across packs: a tag is just a word, so use distinctive ones (`MyCustomContractTag-relay`).

---

## Pattern: counting achievements

Counters count what *happened*, not which contract did it.

```
Weather Satellite (repeatable)                 Weather Network Bonus
  Polar orbit ──► Change Counter +1              Requires: Counter weatherSatellites ≥ 3
  Requires: Counter weatherSatellites < 3
```

See the [walkthrough](Template-Walkthroughs#weather-satellite-and-weather-network-bonus-counters). Counters can also
be **set** (stage numbers: `stationStage = 2`) or **subtracted** (a resource the player "spends").

---

## Pattern: a vessel that lives on

```
Kerbin Station Core                        Kerbin Station Resupply (repeatable)
  Contract Vessel "Kerbin Station"           Contract Vessel "Kerbin Station" (An earlier contract)
  (This contract)                            → only offered while the station exists
  build it ...                               Supply Ship rendezvous with Kerbin Station
```

Further ideas on the same station: **crew rotation** (Vessel Has Astronauts on *Kerbin Station*, at least 4),
**expansion** (Vessel Crew Capacity on *Kerbin Station*, at least 12, and Vessel Has Parts for a lab), or a
**science module** delivered and docked.

**Good to know:**

- The name must match exactly.
- If the vessel is destroyed or recovered, follow-ups stop being offered.
- An expansion contract may want **Requires: Contract** (Completed, ByName, the Core contract) as well, so it waits
  for the core to be finished, not just to exist.

---

## Pattern: branching story

Let the player choose a direction, and remember the choice:

1. Two contracts offered together: *Mun Base Route* and *Minmus Base Route*.
2. Each adds to a counter on **acceptance** (Change Counter docked to Start): Mun sets `baseRoute` to 1, Minmus to 2.
3. Each requires `baseRoute` **exactly 0**, so once one is accepted, the other disappears.
4. Follow-ups require `baseRoute` exactly 1 (Mun line) or exactly 2 (Minmus line).

This works because Contract Configurator re-checks requirements of contracts that are still on **offer**: the
moment one route is accepted, the other offer is withdrawn. Counter requirements aren't re-checked on the
**accepted** contract (unless you set *Check while active* to KeepChecking), so it doesn't cancel itself.

**Careful:** if the accepted contract **fails**, the choice is still recorded. Add a Change Counter (Set, 0) on its
**Fail** end to reopen the choice.

---

## Groups and pacing

Put a programme's contracts in one **Contract Group** (same group name in each):

- **Max. at once 1:** only one contract of the programme is offered or active at a time; the story can't sprawl.
- **Max. completions:** a cap for the whole programme.
- **Display name and agency:** the programme shows under its own name, with its own agency.

Per contract, Contract Settings adds **Repeatable**, **Repeat limit**, **Max offered/active at once**,
**Prestige** and **offer expiry** to control how often each one shows up.

---

## Story contracts

- **Accept automatically** (Contract Settings): the contract is accepted the moment it's offered and never appears as
  an offer. Good for "the next chapter has begun" contracts that follow a completed one.
- **Can be declined / Can be cancelled** off: for chapters the player shouldn't skip.
- **Dialog Message** docked to Start, and **Message Inbox** on Success, carry the story.
- **Unlock Part**, **Experimental Part** and **Give Craft File** reward the player with new tools for the next chapter.

---

## Testing a chain

1. Export every contract in the chain.
2. In a **test career**, use the Alt+F10 window: it lists each contract's requirements and whether they're met.
   Contract Configurator's debug tools can also complete or offer contracts directly; see its documentation.
3. Check the internal names in the export windows match what your Requires: Contract nodes expect.
4. Play each link once in order. Check the counters by looking at contracts that require them.

**Related:** [Requirements](Nodes-Requirements), [Sharing Contracts](Sharing-Contracts#making-a-contract-pack),
[Vessel Tracking](Advanced-Vessel-Tracking)
