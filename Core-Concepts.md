The Contract Builder uses the Mission Builder's editor, but a **contract** is not a **mission**:

- A mission is a self-contained scenario/story that runs while you play it.
- A contract is a **Career mode** checklist that Contract Configurator keeps up to date in the background.

The export translates one into the other. This page explains the rules of that translation, so you can predict what your graph will become.

---

## The four kinds of node

| Kind | Purpose | Needs arrows? | Examples |
|---|---|---|---|
| **Setup** | Describes the contract | No | Contract Settings, Contract Group, Contract Variable, Contract Vessel |
| **Requirement** | Decides **when the contract is offered** | No | Requires: Funds, Requires: Body Milestone |
| **Objective** | Something the player must achieve | Usually | Orbit, Landed Vessel, Collect Science |
| **Action / effect** | Something that **happens** | Placed in the flow | Spawn Kerbal, Change Funds, Message Inbox, Unlock Part |

- Objectives become the contract's **parameters**: the lines with tick boxes in the player's contract window. 
- Actions become **behaviours**: things Contract Configurator does at a given moment.

## Reading the graph

### Arrows mean "then"

```
[Orbit Kerbin] ──▶ [SOI Reached: Mun] ──▶ [Return Home]
```

This becomes three objectives that must be completed **in order**.

**Passed steps stay passed.** Every step of a chain except the last **locks** once it completes, similar to node behaviour in the Mission Builder. Landing and then taking off to fly home doesn't undo "Landed". If a step really must stay true until the end, dock an [Objective Options](Nodes-Logic-and-Flow#objective-options) node onto it and set **Once complete** to **Keep updating**. This is useful when you need more than 1 objective to be met simultaneously i.e., speed and altitude.

### Several arrows out of one node mean "one of these paths"

```
               ┌──▶ [Landed Vessel: Mun] ──▶ ...
[Start] ───────┤
               └──▶ [Landed Vessel: Minmus] ──▶ ...
```

Without a logic group, branching arrows mean **any one** of the paths completes the contract.

### Logic groups: "in any order", "N of these", "none of these"

The **All Of**, **Any Of**, **At Least N** and **At Most N** nodes (Utility category) start branches that **rejoin** at one shared next node:

```
                  ┌──▶ [Science: Crew Report] ──────────┐
[All Of] ─────────┼──▶ [Science: Surface Sample] ───────┼──▶ [Return Home]
                  └──▶ [Plant Flag] ──▶ [Take a photo] ─┘
```

- Each branch can be a **chain** of objectives (done in order within that branch).
- Every branch must end at the **same** next node (the "join").
- Everything after the join is in order again.
- Groups can be nested and repeated, so you can mix "in order" and "any order" freely.

Details for each group: [Logic, Flow and Timing](Nodes-Logic-and-Flow).

### Objectives with no arrows can happen any time

An objective that isn't connected to anything is active **from acceptance**. It can be completed **at any time, by any vessel**, independently of the main flow. Good for side tasks ("also plant a flag somewhere") or, with Objective Options → **Optional**, for bonus objectives.

### Docking (docking nodes, not vessels!)

Drag a node onto another node and it docks underneath. Only some nodes can dock, and only onto certain nodes; while you drag, the nodes it can dock onto are highlighted.

| Node you drag | Can dock onto | Meaning |
|---|---|---|
| Contract Settings | Start | Always docked there; if you drag it away it goes back |
| Contract Group | Start | Contract-wide setting |
| Spawn Vessel, Spawn Kerbal | Start | Spawned when the contract is **accepted** |
| An action (Dialog Message, Message Inbox, Change Funds, Change Counter, Award Experience, Unlock Part...) | Start | Happens when the contract is **accepted** |
| An action | An objective | Happens when **that objective is completed** |
| Objective Options | An objective | Gives that objective its own text, rewards and flags |
| Use Variables | An objective, Spawn Vessel or Spawn Kerbal | Makes it use variables |
| Objectives, requirements, variables, Contract Vessels, logic groups | Nothing | Connect objectives with arrows; the others stand on their own |

Nothing docks onto a node that is itself docked. So a Spawn Kerbal docked to Start can't take a Use Variables: to give a spawned Kerbal a random position, connect the Spawn Kerbal straight after Start with an arrow instead, and dock the Use Variables onto it.

Stock test nodes that the Mission Builder lets you dock onto other nodes (Reach Altitude, Crew Count, Always True, Time Since Node...) can't be docked in the Contract Builder: connect them with arrows.

## When actions happen

Where you put an action node decides **when** it fires:

| Position | When it happens |
|---|---|
| Docked to the **Start** node, or directly after Start with no objective in between | When the contract is **accepted** |
| After an objective (connected from it, or docked onto it) | When that objective **completes** |
| On (or after) a **Success** end node | When the contract **succeeds** |
| On (or after) a **Fail** end node | When the contract **fails** |

Some effects have their own rules: Unlock Part and Unlock Tech only ever happen when the contract completes, and Remove Kerbal happens when the contract ends.

## End nodes, success and failure

Any step of the flow (an objective, or an action on a path) can be made an **end node** in its node settings, ending the contract with **Success** or **Fail**. Setup, requirement and logic-group nodes, docked nodes and whole-contract rules can't.

- **Success**: reaching it completes the objective chain/contract. A contract whose last node has no arrows onward also succeeds when that node completes.
- **Fail**: a branch that can only lead to a Fail end node becomes a **contract-wide failure condition**. A typical one is Start → **Kerbal Killed** (marked Fail): "if this Kerbal dies, the contract fails".

Failure branches must start with a node holding **one** test, followed only by action nodes. See [Failure, Timing and Limits](Advanced-Failure-and-Timing).

## Which vessel is an objective about?

Most objectives have a **vessel picker**. The choices are:

| Choice | Meaning |
|---|---|
| **Active Vessel** / **Any** (the default) | Whatever vessel the player is flying when it's checked. Different objectives can be completed by different vessels |
| A vessel from a **Spawn Vessel** node | That vessel. A *player-built* Spawn Vessel stands for "the player's vessel" |
| **Contract vessel: *name*** | A vessel named by a [Contract Vessel](Nodes-Contract-Setup#contract-vessel) node. The first vessel to complete an objective about it *becomes* that vessel; later objectives must be done by the same vessel |

Logic groups with **Same vessel for all** turned on (the default) make one vessel complete all their branches.

This is the area with the most depth; [Vessel Tracking](Advanced-Vessel-Tracking) covers it fully.

## How requirements work

Requirement nodes (**Requires: ...**) are checked **when Contract Configurator decides whether to offer** the contract. All of them must be met, unless you group them with a **Requirement Group** (all / any / at least N / at most N). By default most are **not** re-checked after the contract is accepted; each requirement's **Check while active** setting changes that. See [Requirements](Nodes-Requirements).

## What the player sees

| In the editor | In the player's contract |
|---|---|
| Title field | Contract title |
| Contract Settings → Description | Contract description |
| Each objective node's name | An objective line. Rename it with Objective Options → *Objective text* |
| Logic group | A line containing its branches. *Text in the contract* replaces the default wording |
| Objective Options → Notes | Extra text under the objective |
| Contract Settings → Synopsis | One-line summary under the title (auto-generated if empty) |

![Side by side: a small graph in the editor (an All Of with two branches, then Return Home), and the same contract's objective list in the in-game contract window.](images/concepts-editor-vs-ingame.png)

## Things a contract can't do

Some Mission Builder ideas have no contract equivalent and therefore can't be represented in the Contract Builder. The Validation Report tells you when you hit one.

- **Loops**: arrows leading back to an earlier node. Contract objectives can't repeat.
- **Docked objectives**: objectives are connected with arrows, never docked.
- **Score**: Mission Score, Accuracy and Score Modifier nodes are dropped.
- **"Less than" time tests** outside a failure branch (use a [Countdown](Nodes-Logic-and-Flow#countdown) instead).
- **Spawning vessels on the launch pad or runway**, and **spawning Kerbals part-way through** (spawning at the start is fine).

Nodes that can't be exported at all are hidden from the sidebar.
