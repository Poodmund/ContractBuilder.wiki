Contract Builder is a KSP 1.12.x mod that turns the Making History Mission Builder into an editor for Contract Configurator contracts. You lay out a contract as a flow of nodes (what the player must do, when the contract is offered, what happens along the way) and press Export. The contract is written as a Contract Configurator config and loaded straight into your running game.

Contracts you make need **only Contract Configurator** to play, so you can share them or build your own contract pack. Players don't need Contract Builder installed.

![The Contract Builder editor with a medium-sized contract open](images/home-editor-overview.png)

---

## Where to start

| If you want to... | Read |
|---|---|
| Install the mod and find your way around the editor | [Getting Started](Getting-Started) |
| Build a complete contract step by step | [Your First Contract](Your-First-Contract) |
| Understand how arrows, groups and vessels turn into a contract | [Core Concepts](Core-Concepts) |
| Look up what a node does | [Node Index](Node-Index), or a category page below |
| Learn from the example templates | [Template Walkthroughs](Template-Walkthroughs) |
| Give your contract to other players | [Sharing Contracts](Sharing-Contracts) |
| Fix an export problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Node reference

Every node you can place in the Contract Builder, grouped by what it's for. Each entry explains the node, its settings, an example, and the nodes it works with.

- [Contract Setup](Nodes-Contract-Setup): Contract Settings, Contract Group, Contract Vessel, Contract Variable, Custom Config
- [Requirements](Nodes-Requirements): the **Requires:** nodes and Requirement Group, which decide when a contract is offered
- [Logic, Flow and Timing](Nodes-Logic-and-Flow): Start and End nodes, All Of, Any Of, At Least N, At Most N, None Of, timers, Custom Objective, and the add-ons Objective Options, Use Variables and Repeat for Each
- [Location and Orbit](Nodes-Location-and-Orbit): landing, orbits, waypoints (Specify Waypoint, Visit Waypoint), orbit slots, flags, returning home
- [Vessel](Nodes-Vessel): parts, antennas, vessel types, staging, docking, recovery, destruction
- [Kerbals](Nodes-Kerbals): crew, passengers, recovery
- [Resources and Science](Nodes-Resources-and-Science): science experiments, resources
- [Actions and Effects](Nodes-Actions-and-Effects): spawning, messages, funds, counters, unlocks and other things that *happen*
- Mod support (shown only when the mod is installed): [SCANsat](Nodes-SCANsat), [RemoteTech](Nodes-RemoteTech), [Kerbalism](Nodes-Kerbalism)

## Advanced topics

For when the basics are comfortable:

- [Vessel Tracking](Advanced-Vessel-Tracking): which vessel an objective is about, multi-vessel contracts, and vessels shared between contracts
- [Variables and Expressions](Advanced-Variables-and-Expressions): contracts that change every time they're offered
- [Contract Chains and Progression](Advanced-Contract-Chains): unlocking contracts with other contracts, tags, counters and groups
- [Importing Contracts](Importing-Contracts): turning an existing Contract Configurator contract (yours, or from a contract pack) into a project
- [Failure, Timing and Limits](Advanced-Failure-and-Timing): deadlines, failure conditions, "don't do this" limits, and objectives that must hold for a time
- [Under the Hood](Advanced-Under-the-Hood): what the export writes, reading the generated config, and Contract Configurator's debug tools

## Requirements

- KSP 1.12.x with the Making History expansion
- Contract Configurator 2.x (which needs ModuleManager)
- Harmony (HarmonyKSP)
- Optional: SCANsat, RemoteTech, Kerbalism for their extra nodes

Source, releases and issue tracker: <https://github.com/Poodmund/ContractBuilder>
