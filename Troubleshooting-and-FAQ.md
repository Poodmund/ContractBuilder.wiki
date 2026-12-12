- [My contract doesn't appear in Mission Control](#my-contract-doesnt-appear-in-mission-control)
- [Export errors and what they mean](#export-errors-and-what-they-mean)
- [Warnings and notes](#warnings-and-notes)
- [Problems in game](#problems-in-game)
- [The editor](#the-editor)
- [FAQ](#faq)
- [Reporting a bug](#reporting-a-bug)

---

## My contract doesn't appear in Mission Control

Work through these in order.

1. **Is this the first export in this KSP install?** The first one needs a **restart** so Contract Configurator can load the Contract Builder's contract group. After that, exports load into the running game.
2. **Is it a Career game?** Contracts only exist in Career mode.
3. **Open Contract Configurator's debug window (Alt+F10).** Find your contract (`CB_<Name>`).
   - **Red, or listed with errors:** it failed to load. The message says why (see [Problems in game](#problems-in-game)).
   - **Loaded, but requirements not met:** expand it to see which requirement is failing. Remember that requirements are about the *career*: "Body Milestone: Orbit, Mun" needs the Mun to have been orbited in *this* save.
   - **Not listed at all:** check the files exist in `GameData\ContractBuilder\Contracts\<Name>\` (or the Contract Group node's *Folder in GameData*). A contract that uses SCANsat, RemoteTech or Kerbalism nodes is skipped entirely when that mod isn't installed; a contract using **Vessel Has Antenna** is skipped when RemoteTech *is* installed.
4. **Contract Configurator offers contracts over time.** Do a scene change, time-warp a little, or decline some other offers to make room. Mission Control only shows a limited number of offers for each prestige level.
5. **Already completed?** Contracts are one-off unless **Repeatable** is on in Contract Settings.
6. **Group limits:** a Contract Group with *Max. at once* 1 won't offer a second contract of the group while one is active.
7. **Variables:** a contract whose variable can't find a value (e.g. "a body orbited but not landed on" when there isn't one) isn't offered.

> **Screenshot Placeholder – `faq-cc-debug-requirements.png`:** The Alt+F10 window with a `CB_` contract expanded and one
> requirement shown as not met.

---

## Export errors and what they mean

Errors stop the export. **Contract Validation Report** lists them and highlights the nodes. Its **Copy Text** button (and the one on the export result) copies the whole report to the clipboard, ready to paste into a bug report or forum post. The most common:

### Flow and structure

| Error | What it means | Fix |
|---|---|---|
| *The mission has no objectives that can become contract parameters* | Nothing for the player to do | Add at least one objective |
| *The mission loops back to this node* / *This branch loops back on itself* | An arrow goes back to an earlier node | Contracts can't repeat steps; remove the loop |
| *All Of needs arrows to the first objective of each branch* | A logic group with nothing after it | Draw an arrow from the group to the first node of each branch |
| *Every branch after All Of must lead to the same next node* | Branches end at different places | Make every branch's last node point to **one** shared node (e.g. Return Home) |
| *This branch ends here instead of rejoining at 'X'* | One branch has no arrow onward | Connect its last node to the shared node |
| *Inside a logic group's branch, a node needs exactly one arrow onward* | A branch splits | Put a second logic group inside the branch |
| *This objective is docked onto '...'* | An objective is docked onto another node (possible in projects made with an earlier version) | Drag it off and connect it with an arrow |
| *Objective Options / Use Variables must be docked onto...* | The node is floating | Dock it onto the objective (or Spawn Kerbal) it's for |

See [Core Concepts: Reading the graph](Core-Concepts#reading-the-graph) and [Logic groups](Nodes-Logic-and-Flow#the-logic-groups).

### Vessels

| Error | Fix |
|---|---|
| *This test needs your vessel, but no earlier objective identifies it* | A test like Test Distance or Docking uses "your vessel", but nothing before it says *which* vessel that is. Add an objective about the vessel earlier in the chain (e.g. Reach Orbit), or use a [Contract Vessel](Nodes-Contract-Setup#contract-vessel) |
| *This failure condition watches your vessel, but no earlier objective identifies it* | Same, for a Fail branch |
| *Docking / distance tests need both vessels to be specific vessels* | Pick a spawned vessel or Contract Vessel on at least one side |
| *Both vessels in this test are your own vessel* | Pick a different vessel for one side |
| *Destroy Vessel / Change Vessel Ownership / Destroy Target: pick a vessel that this contract spawns* | These only work on Spawn Vessel vessels |

See [Advanced: Vessel Tracking](Advanced-Vessel-Tracking).

### Timing and failure

| Error | Fix |
|---|---|
| *'Less than' time limits can only be exported as a failure branch* | For "within N days", use a **Countdown** or the Contract Settings deadline; or put Time Since Node on a Fail branch |
| *Only 'more than N seconds' time tests can be used as a failure condition* | Use greater-than |
| *Failure branches must start with a node holding exactly one test* / *...more than one test or several paths* | A Fail branch is one test (plus optional actions) only |
| *This failure condition is watched from the moment the contract is accepted...* | A Fail branch hanging off a later step still watches from acceptance. Fine if it can't happen before then; otherwise rethink it |
| *'Fail the contract if not met' is a rule for the whole contract...* | Only use it on a Flight Conditions node with no arrows. For "fail if X happens later", use a Fail branch |
| *'Hidden until it's the next step' only applies to objectives connected in order* | The objective isn't a step in a chain; remove the option |
| *'...' is marked as an End node, but it's a setup node / a requirement / a logic group / docked...* | Untick **End node** on that node and tick it on the last step of the path instead (for a logic group: the node its branches join, or later) |
| *'Equal to' comparisons for continuous values can't be exported* | Use greater than / less than (altitude, speed, mass...) |

See [Advanced: Failure, Timing and Limits](Advanced-Failure-and-Timing).

### Stock node limits

| Error | Fix |
|---|---|
| *Orbit test uses an open (escape) orbit* / *periapsis is below the surface* | Reshape the orbit, or use Reach Orbit (situation Escaping for escapes) |
| *Only 'closer than' distance tests can be exported* | Turn "further than" around, or use a Fail branch |
| *Undocking tests aren't supported* | Use Docking (or Part Docking set to docked) |
| *'...' is never identified: no objective is about it* | A Contract Vessel is only ever the *other* vessel of a Docking, Test Distance or Connected to Vessel test, so the contract never learns which craft it is. Add an objective about it first (e.g. New Vessel or Reach Orbit with that vessel picked) |
| *Kerbal Recovery needs a specific Kerbal* | Pick a Kerbal from Contract Kerbals |
| *Spawning a Kerbal part-way through... (only at the start)* | Connect Spawn Kerbal straight after Start |
| *Spawning '...' on a launch pad or runway isn't supported* | Spawn it landed elsewhere, or in orbit |
| *This objective needs the vessel to be flying / splashed down at X* | The body has no atmosphere / no ocean |

### Fields

Messages that start with a node's name (*Vessel Has Parts: 'at most' is lower than 'at least'*, *Change Counter: the counter name must start with a letter...*, *Orbit Slot: the slot name 'X' is already used in this contract*) point to a setting on that node. Click the highlighted node and fix the field.

### Variables

| Error | Fix |
|---|---|
| *'@/x' is used (in ...) but there's no Contract Variable called 'x'* | Check the spelling, including case: `@/Target` and `@/target` are different |
| *Use Variables: '@/x' is used as a latitude or longitude, so it must be a Number variable* | Change the variable's type to Number |
| *Contract variables use each other in a loop* | Variable A uses B and B uses A; break the loop |
| *Contract Settings: the generic title is used before the variables are worked out, so it can't use @/x* | The generic title/description must be plain text, without `@/` variables |
| *Orbit Slot: ... it needs a fixed body, not a variable* | Pick a real body for Orbit Slot |

---

## Warnings and notes

Warnings and notes **don't stop the export**. They tell you something was adjusted. Common ones:

- *Removing funds when 'X' is completed can't be exported* → objectives can only pay. Use a penalty in Contract Settings instead.
- *Unlocking parts happens when the contract is completed, not at this point* → Unlock Part / Unlock Tech always happen at completion.
- *X has no atmosphere, so 'FlyingLow' was changed to 'InSpaceLow'* → science situations on airless bodies.
- *Specific Orbit: the player must match this orbit ... within 10% (from 90% accuracy)* → the orbit you drew is shown in the player's map and must be matched that closely; lower the accuracy for more leeway, or use Reach Orbit for loose limits.
- *This spawn is reachable from several branches; it happens on the first one only.*

Everything is also written to `export-report.txt` in the contract's folder.

---

## Problems in game

**Contract Configurator shows a load error for my contract.** Open the Alt+F10 window and read the message, then check `KSP.log` for lines with `ContractConfigurator` near your contract's name. Lines from the Contract Builder itself start with `[ContractBuilder]`. If the export succeeded but CC rejects it, it's probably a Contract Builder bug; please report it (see below).

**"unexpected attribute 'vessel'" warning in the log.** Harmless. Contract Configurator logs it for its *IsNotVessel* check, which the Contract Builder uses for **Not That Vessel** and for keeping Contract Vessels apart.

**An objective completed and then un-completed.** Objectives in a chain lock once completed, but objectives in an **unconnected** (any time) set, or inside a logic group, keep being checked. For "do this at some point", put it in a chain or set **Lock when complete** in its Objective Options.

**The contract completed with the wrong vessel.** An objective with *Active Vessel* counts whatever the player is flying, and each step can be done by a different craft, even in a chain. To tie steps to one craft, pick the same **Contract Vessel** in each of them, or put them in a logic group with *Same vessel for all*. See [Vessel Tracking](Advanced-Vessel-Tracking).

**The spawned vessel / Kerbal didn't appear.** Spawns happen when the contract is **accepted** (or the objective before them completes), not when it's offered. Check `KSP.log` for craft file errors. If you moved the contract folder, the craft path no longer matches (see [Sharing Contracts](Sharing-Contracts#where-players-put-the-files)).

**The orbit slot markers vanished.** If the game's *maximum persistent debris* setting is 0, KSP may clear them.

**My changes don't show.** Re-export after every change. Contracts already **offered** or **accepted** keep their old version; decline or cancel them, or wait for a new offer.

---

## The editor

**The Contract Builder button is missing from the main menu.** Check that Making History is installed, and that `GameData` contains `ContractBuilder` and Harmony (`000_Harmony`).

**A node I want isn't in the sidebar.** Nodes that can't become a contract are hidden. Mod nodes only show when the mod is installed. See the [Node Index](Node-Index).

**Vessel Destroyed or Vessel Lost (Fail)?** Vessel Destroyed is an objective (destroy the vessel, e.g. an impactor). Vessel Lost (Fail) is the Mission Builder's own Vessel Destroyed node, renamed: it only works as a failure condition. See [Vessel nodes](Nodes-Vessel#vessel-lost-fail).

**There's no search box in the node list.** The search box also returned Mission Builder nodes, including ones a contract can't use, so it's hidden. Browse the categories, or use the [Node Index](Node-Index).

**A node won't dock.** Only some nodes dock, and only onto certain nodes: see [Core Concepts: Docking](Core-Concepts#docking-docking-nodes-not-vessels). Objectives are connected with arrows.

**Where are my projects?** In `<KSP>\ContractBuilder\`, separate from the Mission Builder's `Missions\` folder. They appear under **My Contracts** in the Open dialog.

---

## FAQ

**Do players need the Contract Builder to play my contracts?**
No. Only Contract Configurator (and SCANsat, RemoteTech or Kerbalism if the contract uses their nodes).

**Can I edit the exported .cfg by hand?**
Yes; it's an ordinary Contract Configurator config. But the next export from the Contract Builder overwrites it, and the Contract Builder can't import a `.cfg`. If you hand-edit, keep a copy elsewhere.

**Can I convert an existing Contract Configurator contract into a Contract Builder project?**
No; the Contract Builder only exports.

**Can I use my Mission Builder missions?**
The Contract Builder keeps its projects separately. Mission Builder nodes that have contract equivalents are available, so you can rebuild a mission as a contract.

**Why do my contract's rewards look different in game?**
Contract Configurator scales rewards by the **target body** and the game's difficulty settings, like stock contracts.

**How do I make a contract that's offered only once something else has happened?**
Requirements: [Requires: Contract](Nodes-Requirements#requires-contract), [Requires: Counter](Nodes-Requirements#requires-counter), [Requires: Body Milestone](Nodes-Requirements#requires-body-milestone) and others. See [Contract Chains](Advanced-Contract-Chains).

**How do I make the player do something "within 30 days"?**
The Contract Settings **deadline**, or a **Countdown** node. See [Failure, Timing and Limits](Advanced-Failure-and-Timing).

**Can a contract pick a different body or location each time?**
Yes: [Contract Variable](Nodes-Contract-Setup#contract-variable) and [Use Variables](Nodes-Logic-and-Flow#use-variables).

**Does a timed objective (e.g. "stay 30 days") need the player to stay in that vessel?**
No. Durations count in game time, in the background, even at the Space Center or during time warp.

**Can I show the player a message on screen (the stock "Show Screen Message")?**
Not as a screen message; use **Dialog Message**, **Display Message** (pop-ups) or **Message Inbox**.

---

## Reporting a bug

Open an issue at <https://github.com/Poodmund/ContractBuilder/issues> with:

1. What you did and what happened.
2. The project folder (from `<KSP>\ContractBuilder\`), or the template you started from.
3. The exported `.cfg` and `export-report.txt`, if the export ran.
4. `KSP.log` (in the KSP folder), especially lines starting `[ContractBuilder]` and any `ContractConfigurator` errors.
5. Your KSP, Contract Configurator and Contract Builder versions, and any related mods (SCANsat, RemoteTech, Kerbalism).
