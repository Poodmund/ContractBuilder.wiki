This page takes you from installing the mod to seeing your contract in Mission Control. If you've used the Making History Mission Builder before, much of the editor will look familiar; the differences are explained as we go.

## 1. Install

You need:

| Mod | Why |
|---|---|
| KSP 1.12.x with Making History | The Contract Builder is built on the Mission Builder's editor |
| Contract Configurator 2.x | Runs the contracts you make. It needs ModuleManager |
| Harmony (HarmonyKSP) | Lets Contract Builder adjust the editor |
| SCANsat, RemoteTech, Kerbalism (optional) | Each adds its own category of nodes |

**Recommended:** Install via CKAN. CKAN also prompts users to install the dependencies.

Manual: Copy the `ContractBuilder` folder from the release .zip into your KSP `GameData` folder, alongside the mods above. 

## 2. Open the Contract Builder

On the main menu, click **Contract Builder**, just under **Mission Builder**. If the button is missing, check that Making History is installed and that Harmony and Contract Builder are in `GameData`.

![The KSP main menu with the Contract Builder button highlighted, directly under Mission Builder](images/start-main-menu.png)

You'll be taken to the Contract Builder where you can create a new contract or open an existing one. The **Open** dialog has two tabs:

- **My Contracts**: your own projects, saved in `<KSP>\ContractBuilder\` (separate from the Mission Builder's `Missions\` folder).
- **Example Templates**: 52 ready-made contracts that ship with the mod. Open one to see how it's built. Saving it creates your own copy under My Contracts; the template itself never changes.

![The Open dialog showing the My Contracts and Example Templates tabs, with the Example Templates list visible.](images/start-open-dialog.png)

## 3. The editor at a glance

![A new, empty contract in the editor with annotations.](images/start-editor-annotated.png)

| Area | What it's for |
|---|---|
| **Title field** (top) | The contract's name. It's used as the contract's title in Mission Control and for the file names |
| **Sidebar** (left) | Node categories. Drag a node onto the canvas to add it |
| **Canvas** (middle) | Your contract: nodes connected by arrows |
| **Settings pane** (right) | The selected node's settings. Many fields have tooltips; hover over them. Fields that only matter for some choices appear when you make them (e.g. Visit Location's *Near vessel* only with Location NearVessel); values in hidden fields are kept |
| **Contract Validation Report** | Lists every problem that would stop or change the export, and highlights the nodes concerned |
| **Import Contract** (right of the Validation Report button) | Turns an existing Contract Configurator contract into a new project. See [Importing Contracts](Importing-Contracts) |
| **Export Contract** (right of Import Contract) | Writes the contract and loads it into the game |

The Contract Builder only offers nodes that can become part of a contract. Mission-only controls (test flight, scoring, the briefing window and so on) are hidden.

### Node categories

| Category | Contains |
|---|---|
| **Contract** | Contract setup (settings, group, variables, contract vessels, objective options) and the **Requires:** nodes |
| **Vessel**, **Kerbal**, **Location** | Objectives about vessels, crew, and where the vessel is |
| **Resources and Science** | Science experiments, resources, part unlocks |
| **Utility** | Logic groups (All Of, Any Of...), timers, messages, counters |
| **Spawnable** | Spawn Vessel and Spawn Kerbal |
| **Currency and Score** | Change Funds |
| **SCANsat**, **RemoteTech**, **Kerbalism** | Only when that mod is installed |

## 4. The pieces of a contract

Every contract is built from four kinds of node. Keeping them apart in your head makes everything else easier.

| Kind | What it does | Examples |
|---|---|---|
| **Setup** | Describes the contract itself. Not connected to anything | Contract Settings, Contract Group, Contract Variable, Contract Vessel |
| **Requirements** | Decide **when the contract is offered**. Not connected to anything | Requires: Body Milestone, Requires: Tech Researched |
| **Objectives** | What the player must **do**. Connected with arrows | Orbit, Landed Vessel, Collect Science, Visit Location |
| **Actions / effects** | Things that **happen** at a point in the contract | Spawn Kerbal, Message Inbox, Change Funds, Unlock Part |

Two nodes are always there:

- The **Start node**: the contract begins here (when the player accepts it). Its settings pane only shows **Contract Kerbals**, the roster of named Kerbals that Spawn Kerbal, Kerbal Recovery and Kerbal Killed nodes pick from. The rest of the Mission Builder's start settings don't apply to contracts and are hidden.
- **Contract Settings**: added automatically and docked to the Start node. This is where the description, rewards, deadline, repeatability and so on live. See [Contract Setup](Nodes-Contract-Setup#contract-settings).

## 5. Arrows, docking and "no arrows"

- **An arrow means "then"**: A → B means do A, then B.
- **Docking** puts one node onto another: drag a node onto another node until it snaps underneath it.
  - Actions docked to the Start node happen **when the contract is accepted**; actions docked onto an objective happen when that objective is completed.
  - Objective Options and Use Variables are docked onto the objective they change.
  - Only some nodes can dock; while you drag one, the nodes it can dock onto are highlighted. See [Core Concepts: Docking](Core-Concepts#docking-docking-nodes-not-vessels).
- **Objectives with no arrows** (not connected to anything) can be done **at any time**, by any vessel, alongside the main flow.
- **Setup and requirement nodes** don't need arrows; place them anywhere on the canvas.

![Start node with Contract Settings docked underneath it, and an Objective Options node docked onto an Orbit node.](images/start-docking.png)

[Core Concepts](Core-Concepts) explains exactly how the graph becomes a contract.

## 6. Name and save

Type the contract's name in the **title field** at the top of the editor, then press **Save**. Saving goes straight ahead; the Mission Builder's briefing window doesn't apply to contracts and isn't shown.

## 7. Check and export

1. Click **Contract Validation Report**. Fix anything listed as an error; the affected nodes are highlighted. Warnings and notes tell you about things that were adjusted or approximated; read them, but they don't stop the export.
2. Click **Export Contract**. A window confirms the export ("Contract Exported", with the contract's internal name) and lists any warnings. If there are errors, it says "Contract Not Exported" and the Validation Report shows them.

![The "Contract Exported" window showing the internal name.](images/start-export-dialog.png)

The contract is written to:

```
GameData\ContractBuilder\Contracts\<Name>\<Name>.cfg          the contract
GameData\ContractBuilder\Contracts\<Name>\export-report.txt   what was dropped or approximated
GameData\ContractBuilder\Contracts\<Name>\Ships\              craft for any Spawn Vessel nodes
GameData\ContractBuilder\Contracts\CB_ContractGroup.cfg       the contract group (shared by your contracts)
```

A [Contract Group](Nodes-Contract-Setup#contract-group) node can export to a different folder in GameData instead, which is useful for contract packs.

The contract's internal name is `CB_` plus the title without spaces or punctuation (e.g. "Mun Flag Run" becomes `CB_MunFlagRun`). Other contracts refer to it by this name.

> **The very first export** in a KSP install needs one restart, so Contract Configurator can load the Contract Builder's contract group. After that, every export loads straight into the running game; just re-export after changes.

## 8. Test it in game

1. Load a **Career** save (contracts only exist in Career mode).
2. Make sure the contract's requirements are met. If you added **Requires:** nodes, the contract won't be offered until they are.
3. Press **Alt+F10** to open **Contract Configurator's debug window**. It lists every contract type, shows load errors, and tells you which requirements are or aren't met.
4. Open **Mission Control**. Contract Configurator offers contracts over time, so if yours isn't there yet, time-warp a little or decline a few other offers.

![Contract Configurator's Alt+F10 debug window with a CB_ contract expanded, showing its requirements (one met, one not met).](images/start-cc-debug.png)

![Mission Control showing an exported Contract Builder contract offered, with its objectives and rewards visible.](images/start-mission-control.png)

## Where next?

- Build one from scratch: [Your First Contract](Your-First-Contract)
- Learn the rules of the graph: [Core Concepts](Core-Concepts)
- Browse what's available: [Node Index](Node-Index)
