# Sharing Contracts

Exported contracts are ordinary Contract Configurator configs. Players need **Contract Configurator** (and
ModuleManager, which it needs), plus **SCANsat**, **RemoteTech** or **Kerbalism** if the contract uses their nodes.
They **don't** need the Contract Builder, Making History, or Harmony.

---

## What to share

After exporting, look in `GameData\ContractBuilder\Contracts\`:

```
GameData\ContractBuilder\Contracts\
├── CB_ContractGroup.cfg            ← the default group (or CB_Group_<name>.cfg for your own group)
├── MunRescueExpedition\
│   ├── MunRescueExpedition.cfg     ← the contract
│   ├── export-report.txt           ← notes for you; harmless to include or leave out
│   └── Ships\                      ← craft for Spawn Vessel nodes (only if the contract has any)
└── WeatherSatellite\
    └── WeatherSatellite.cfg
```

Share:

1. **Each contract's folder**, including its `Ships\` folder if it has one.
2. **The group file** the contracts belong to: `CB_ContractGroup.cfg` for the default group, or
   `CB_Group_<name>.cfg` if you used a [Contract Group](Nodes-Contract-Setup#contract-group) node.

**The group file is required.** Contract Configurator won't load a contract whose group isn't defined. Include it
**once**: two copies of the same group would clash.

> 📷 **Screenshot – `share-explorer-folder.png`:** Windows Explorer showing `GameData\ContractBuilder\Contracts\` with
> a contract folder, its Ships folder and the group file, the files to share highlighted.

---

## Where players put the files

**Simplest: keep the same layout.** Zip `GameData\ContractBuilder\Contracts\...` (the contract folders and the group
file) so players unzip it into their `GameData` and get exactly the same paths.

**Keep the path if the contract spawns vessels.** A Spawn Vessel node refers to its craft by its path inside GameData
(`ContractBuilder/Contracts/<Name>/Ships/<craft>.craft`). If the contract folder moves, the craft isn't found. Contracts
without Spawn Vessel can go anywhere under GameData.

---

## Making a contract pack

1. Give your contracts their **own group**: dock a **Contract Group** node in each one, with the same group name
   (e.g. `PoodsMunProgram`), display name and agency. Players then see your pack's name in Contract Configurator's
   windows, and you can set group-wide limits.
2. Use **distinctive names** for anything shared between all contracts in the game:
   - contract titles (the internal name is `CB_` + the title, so two packs with a "Mun Landing" contract would clash);
   - **counters** (`poodWeatherSats`, not `sats`);
   - **Contract Vessel** names that later contracts look up (`Pood Station Alpha`, not `Station`);
   - contract **tags**.
3. **Test in a clean install**: KSP, Contract Configurator, ModuleManager, your files, and nothing else (plus any mod
   your contracts need). Check the Alt+F10 debug window for load errors.
4. **Write down the requirements**: Contract Configurator, plus SCANsat, RemoteTech or Kerbalism where used.
5. **Licence**: choose a licence for your pack. Craft files you include should be your own.

> **Contracts for SCANsat, RemoteTech or Kerbalism** are exported with a `NEEDS[...]` clause, so they're quietly
> skipped in games without that mod. A pack can mix them with ordinary contracts safely.

---

## Sharing the project (for others to edit)

The exported `.cfg` is the *result*. To let someone else open and change your contract in the Contract Builder, share
the **project** instead: its folder in `<KSP>\ContractBuilder\` (the one listed under **My Contracts**). They put it in
their own `<KSP>\ContractBuilder\` folder and it appears under My Contracts.

**Keep your projects.** The Contract Builder can't read an exported `.cfg` back in; to change a contract later, edit
the project and export again.

---

## Updating a shared contract

- Re-export, then share the new `.cfg`. Players replace the old file.
- **Changing the title changes the internal name** (`CB_...`): to players it's a brand new contract, and any other
  contract that refers to the old name (Requires: Contract) stops matching. Keep titles stable once shared; the
  description, synopsis and other texts in Contract Settings can change freely.
- Contracts players have **already accepted** were saved with their objectives at the time. Small changes are usually
  fine, but changing the objectives a lot can confuse contracts in progress, so suggest players finish or cancel
  them before updating, and mention it in your release notes.

**Related:** [Contract Chains and Progression](Advanced-Contract-Chains),
[Under the Hood](Advanced-Under-the-Hood), [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
