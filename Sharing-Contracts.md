Exported contracts are ordinary Contract Configurator configs. Players need **Contract Configurator** (and Harmony and ModuleManager, which it needs), plus **SCANsat**, **RemoteTech** or **Kerbalism** if the contract uses their nodes. They **don't** need the Contract Builder, Making History, or Harmony.

---

## What to share

After exporting, look in the export folder: `GameData\ContractBuilder\Contracts\`, or the **Folder in GameData** set on your [Contract Group](Nodes-Contract-Setup#contract-group) node. The export window shows where each contract went.

```
GameData\ContractBuilder\Contracts\
├── CB_ContractGroup.cfg            ← the default group (or CB_Group_<name>.cfg for your own group)
├── CB_GroupPart_<group>__<contract>.cbpart   ← Contract Builder working files; KSP ignores them
├── MunRescueExpedition\
│   ├── MunRescueExpedition.cfg     ← the contract
│   ├── export-report.txt           ← notes for you; harmless to include or leave out
│   └── Ships\                      ← craft for Spawn Vessel nodes (only if the contract has any)
└── WeatherSatellite\
    └── WeatherSatellite.cfg
```

Share:

1. **Each contract's folder**, including its `Ships\` folder if it has one.
2. **The group file** the contracts belong to: `CB_ContractGroup.cfg` for the default group, or `CB_Group_<name>.cfg` if you used a [Contract Group](Nodes-Contract-Setup#contract-group) node.

**The group file is required.** Contract Configurator won't load a contract whose group isn't defined. Include it **once**: two copies of the same group would clash. With [nested groups](Nodes-Contract-Setup#contract-group), the child groups are inside their outermost group's file, so that one file covers them all (a child's own `CB_Group_<name>.cfg`, if left from before, is emptied and can be deleted).

The `.cbpart` files are the Contract Builder's working copies of each contract's group settings and group variables, used to rebuild the group files. KSP doesn't load them; leaving them out of a shared pack is fine, but keep them in your own copy.

> **Screenshot Placeholder – `share-explorer-folder.png`:** Windows Explorer showing `GameData\ContractBuilder\Contracts\` with
> a contract folder, its Ships folder and the group file, the files to share highlighted.

---

## Where players put the files

**Keep the layout you exported.** Zip the export folder with its path from `GameData` (for example `GameData\MyContractPack\Contracts\...`, with the contract folders and the group file) so players unzip it into their `GameData` and get exactly the same paths.

**This matters if a contract spawns vessels.** A Spawn Vessel node refers to its craft by its path inside GameData (`<export folder>/<Name>/Ships/<craft>.craft`). If the contract folder moves, the craft isn't found. Contracts without Spawn Vessel can go anywhere under GameData.

**Packs: export into your own folder.** Rather than shipping files from `GameData\ContractBuilder\`, set **Folder in GameData** on your Contract Group node (e.g. `MyContractPack/Contracts`) and export again: the contracts, their craft and the group file are written there, with craft paths to match. Then share that folder as it is.

---

## Making a contract pack

1. Give your contracts their **own group**: dock a **Contract Group** node in each one, with the same group name (e.g. `MyCustomMunProgram`), display name, agency and **Folder in GameData** (e.g. `MyCustomMunProgram/Contracts`). Players then see your pack's name in Contract Configurator's windows, you can set group-wide limits, and the whole pack is exported into its own folder.
2. Use **distinctive names** for anything shared between all contracts in the game:
   - contract titles (the internal name is `CB_` + the title, so two packs with a "Mun Landing" contract would clash);
   - **counters** (`myCustomCounterWeatherSats`, not `sats`);
   - **Contract Vessel** names that later contracts look up (`My Custom Station Alpha`, not `Station`);
   - contract **tags**.
3. **Test in a clean install**: KSP, Contract Configurator, ModuleManager, your files, and nothing else (plus any mod your contracts need). Check the Alt+F10 debug window for load errors.
4. **Write down the requirements**: Contract Configurator, plus SCANsat, RemoteTech or Kerbalism where used.
5. **Licence**: choose a licence for your pack. Craft files you include should be your own.

> **Contracts for SCANsat, RemoteTech or Kerbalism** are exported with a `NEEDS[...]` clause, so they're quietly skipped in games without that mod. A pack can mix them with ordinary contracts safely.

---

## Sharing the project (for others to edit)

The exported `.cfg` is the *result*. To let someone else open and change your contract in the Contract Builder, share the **project** instead: its folder in `<KSP>\ContractBuilder\` (the one listed under **My Contracts**). They put it in their own `<KSP>\ContractBuilder\` folder and it appears under My Contracts.

**Keep your projects.** The Contract Builder can't read an exported `.cfg` back in; to change a contract later, edit the project and export again.

---

## Updating a shared contract

- Re-export, then share the new `.cfg`. Players replace the old file.
- **Changing the title changes the internal name** (`CB_...`): to players it's a brand new contract, and any other contract that refers to the old name (Requires: Contract) stops matching. Keep titles stable once shared; the description, synopsis and other texts in Contract Settings can change freely.
- Contracts players have **already accepted** were saved with their objectives at the time. Small changes are usually fine, but changing the objectives a lot can confuse contracts in progress, so suggest players finish or cancel them before updating, and mention it in your release notes.

### Related

[Contract Chains and Progression](Advanced-Contract-Chains) · [Under the Hood](Advanced-Under-the-Hood) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
