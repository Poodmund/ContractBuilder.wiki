# Logic, Flow and Timing Nodes

These nodes shape **how** the player works through the contract: order, choice, limits and time. Most are in the
**Utility** category.

| Node | Category | In one line |
|---|---|---|
| [Start node](#start-node) | (always present) | Where the contract begins: on acceptance |
| [End nodes](#end-nodes-success-and-fail) | (node setting) | Finish the contract with Success or Fail |
| [All Of](#all-of) | Utility | Every branch, in any order |
| [Any Of](#any-of) | Utility | Any one branch |
| [At Least N](#at-least-n) | Utility | N of the branches, in any order |
| [At Most N](#at-most-n) | Utility | A limit: doing more than N branches fails the contract |
| [Always True](#always-true) | Utility | A step that passes immediately |
| [Time Since Node](#time-since-node) | Utility | Wait a time after an earlier step |
| [Time Since Accepted](#time-since-accepted) | Utility | Wait a time after acceptance |
| [Countdown](#countdown) | Utility | A time limit for the contract |
| [Mission Clock](#mission-clock) | Utility | Shows elapsed time in the contract |

---

## Start node

Always present, and can't be deleted. The contract begins here when the player **accepts** it.

- Draw arrows from Start to the first objective(s).
- **Actions docked to Start** happen on acceptance: spawn a vessel or Kerbal, send a message, pay an advance.
- Contract Settings is always docked here, and Contract Group docks here too.
- Objectives can't be docked to Start: leave them unconnected to make them "any time" objectives.
- Its settings pane shows **Contract Kerbals**: the roster of named Kerbals that Spawn Kerbal, Kerbal Recovery and
  Kerbal Killed pick from. Create a Kerbal here (e.g. "Jedmund Kerman") before a Spawn Kerbal node can use them.

> 📷 **Screenshot – `node-start-kerbals.png`:** The Start node selected, with the Contract Kerbals pane showing the
> Contract Kerbals list and a custom Kerbal being added.

---

## End nodes (Success and Fail)

Any node can end the contract: in the node's settings, mark it as a **Contract End** and choose **Success** or
**Fail**. You can also give it end text.

- **Success:** reaching it completes the contract. A chain whose last node has no arrows onward also completes the
  contract when that node completes, so you don't strictly need a Success end node.
- **Fail:** a branch that can **only** lead to a Fail end becomes a **failure condition** that applies to the whole
  contract.

**Example:** Start → **Kerbal Killed** (Jedmund Kerman), marked as a **Fail** end. If Jedmund dies at any point, the
contract fails.

**Rules for failure branches:** the branch must start with a node holding exactly **one** test, followed only by
action nodes (e.g. a message). More is reported as an error. See
[Failure, Timing and Limits](Advanced-Failure-and-Timing).

---

## The logic groups

All four groups work the same way:

1. Draw an arrow from the group node to the **first objective of each branch**.
2. A branch can be a **chain** of objectives; within a branch they're done in order.
3. Every branch must end with an arrow to the **same next node**: the "join", e.g. Return Home, a message, or
   another group.
4. Everything from the join onward is in order again.

```
                    ┌──▶ [A1] ──▶ [A2] ──┐
[Start] ──▶ [All Of]┼──▶ [B] ────────────┼──▶ [Return Home]
                    └──▶ [C] ────────────┘
```

> 📷 **Screenshot – `node-all-of-branches.png`:** An All Of node with three branches (one of them a two-step chain)
> all rejoining at a Return Home node.

Shared settings:

| Field | Default | Notes |
|---|---|---|
| **Same vessel for all** | on | All Of / Any Of / At Least N. **On**: one vessel must complete all the branches (e.g. a Grand Tour). **Off**: any vessel can complete each branch. Steps *after* the group aren't tied to that vessel unless they pick the same [Contract Vessel](Nodes-Contract-Setup#contract-vessel) |
| **Text in the contract (optional)** | | Replaces the group's default line in the player's contract |

Groups can be **nested** (a branch can contain another group) and **repeated** along the chain.

**Errors you might see:**

- "Every branch after *group* must lead to the same next node": a branch ends somewhere else, or not at all.
- "Inside a logic group's branch, a node needs exactly one arrow onward."
- "*Group* needs arrows to the first objective of each branch."

### All Of

**Every** branch must be completed, in any order.

**Example:** "Take a crew report, a surface sample and an EVA report on the Mun, in any order, then return home."
Three Science Experiment branches → All Of → join at Return Home.

### Any Of

**Any one** branch is enough.

**Example:** "Land on the Mun **or** on Minmus." Two Landed Vessel branches joining at Return Home.

(Several arrows out of an ordinary node also mean "one of these paths", but without a shared join. Any Of is
clearer, and lets you continue afterwards.)

### At Least N

At least **How many branches** of them must be completed, in any order. N must be between 1 and the number of
branches.

**Example:** "Visit at least 3 of these 5 anomalies." Five Visit Location branches, At Least N with `3`.

### At Most N

A **limit**, not a step. It counts as done straight away, so the join follows at once. If the player completes
**more than** *Most branches allowed* of the branches, by any vessel and at any time, the contract **fails**. Use
`0` for things that must not happen at all.

**Example:** "Land on the Mun, but don't touch Minmus while this contract runs." At Most N with `0` and one branch,
**Landed Vessel: Minmus**, joining at **Land on the Mun**. Remember that limits count **every** vessel: a landing on
Minmus by any craft fails the contract.

---

## Always True

A step that passes immediately. It's removed on export and is mostly useful as a tidy join point or placeholder.
(Its opposite, Always False, can't be exported and is hidden.)

**Docking:** the Mission Builder lets Always True, Time Since Node, Time Since Accepted and stock tests such as Reach
Altitude and Crew Count dock onto other nodes. In the Contract Builder they can't be docked; connect them with arrows.

---

## Time Since Node

Waits a set time after an **earlier node** completed. Use **greater than**: "at least N time after".

**Example:** "Two days after reaching orbit, take a crew report": Orbit → **Time Since Node** (node: the Orbit node,
greater than 2 days) → Science Experiment (crew report).

**It only waits.** It doesn't check that the vessel *stays* in orbit during those days. See
[Failure, Timing and Limits](Advanced-Failure-and-Timing#holding-a-condition-for-a-time).

**Good to know:** only **greater than** works as an objective. To set a time *limit*, put a time node
(greater than N) on a **failure branch**: Start → Time Since Accepted (greater than 30 days), marked as a **Fail**
end node, means "fail if 30 days pass". That becomes a timer that fails the contract. A [Countdown](#countdown)
does the same job more directly.

## Time Since Accepted

The stock *Time of Mission* node, renamed for contracts: a set time must have passed **since the contract was
accepted**. Same rules as Time Since Node.

---

## Countdown

A **time limit**. Leave it **unconnected**. If the time runs out before the contract is completed, the contract
fails.

| Field | Default | Notes |
|---|---|---|
| Time limit (days) | 10 | |
| Starts | ContractAccepted | Or **NextLaunch**: the clock starts at the next launch |

Projects made with an earlier version may have had *Running out fails the contract* turned off. That option was
removed (the contract could then never be completed once time ran out); such projects now export with a warning, and
the countdown fails the contract.

**Example:** "Reach orbit within 3 days of your next launch": Countdown, 3 days, Starts NextLaunch.

**Versus the deadline:** Contract Settings' *Deadline* is the simple "complete within N days of acceptance".
Countdown adds the **NextLaunch** start.

## Mission Clock

Shows how long the contract has been running, from acceptance or the next launch. It's **always complete**, so it's
informational only. Leave it unconnected.
