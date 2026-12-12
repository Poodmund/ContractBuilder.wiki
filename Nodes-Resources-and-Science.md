Objectives about **science** and **resources**. **Category: Resources and Science.** Nodes marked *(CB)* are added by the Contract Builder.

The part and tech *effects* in this category (Unlock Part, Unlock Tech, Experimental Part) are on [Actions and Effects](Nodes-Actions-and-Effects).

| Node | In one line |
|---|---|
| [Collect Science](#collect-science) *(CB)* | Run (or bring back) a science experiment somewhere |
| [Science Experiment](#science-experiment) | The stock version (older projects; use Collect Science) |
| [Vessel Has Resource](#vessel-has-resource) *(CB)* | Carry an amount of a resource, or have that much tank space |
| [Resource Use Rate](#resource-use-rate) *(CB)* | Use or produce a resource at a rate |

---

## Collect Science

*(CB)* Collect science with an experiment, optionally on a body, in a biome or situation, and optionally bring the data home. Science from **any vessel** counts.

The **Experiment**, **Celestial body** and **Biome** lists come from your game, so experiments, planets and biomes added by mods (Kerbalism, planet packs...) are offered when those mods are installed.

| Field | Notes |
|---|---|
| Experiment | **Any**, or any experiment the game knows (shown as *title (id)*) |
| Celestial body | **Any**, a body, or a body variable |
| Biome | **Any**, a biome of the body picked above, or a biome variable. The list changes when you pick another body (and a fixed biome is cleared). The KSC's areas (Launch Pad, Runway...) appear when the game has loaded them |
| Situation | **Any**, SrfLanded, SrfSplashed, FlyingLow, FlyingHigh, InSpaceLow, InSpaceHigh |
| Collected | **Any**, **Surface** (landed or splashed) or **Space** (flying in the atmosphere doesn't count) |
| Data must be | **CollectOnly** (running it is enough), **Recover**, **Transmit**, **RecoverOrTransmit**, or **Ideal** (recovered, or transmitted if that gives the full science) |

**Examples:**

- "Crew report from Mun orbit": `crewReport`, Mun, InSpaceLow.
- "Bring back a surface sample from Minmus": `surfaceSample`, Minmus, SrfLanded, **Recover**.
- "Transmit a temperature scan from anywhere on Duna's surface": `temperatureScan`, Duna, Collected **Surface**, **Transmit**.
- "A crew report from a biome with science left": Biome set to a biome variable (preset *With science left*).

**Good to know:**

- A fixed biome needs a fixed body. With a body variable, use a biome variable instead.
- On airless bodies, "flying" situations don't exist: FlyingLow/FlyingHigh become InSpaceLow/InSpaceHigh (with a note in the export report). Impossible situations (splashed on a body with no ocean) and a situation that contradicts *Collected* are errors.
- An experiment or biome from a mod that's no longer installed stays in the project, marked *(not installed)* or *(not found)*.
- With **Kerbalism**, experiments run over time and are transmitted gradually; Kerbalism reports completed science to the game in the normal way, so this objective still works.

---

## Science Experiment

**Older projects only:** the Contract Builder no longer offers this node in the sidebar ([Collect Science](#collect-science) does more). Projects and templates that already use it still open and export as before.

*Stock.* Perform a science experiment, optionally in a situation, on a body, in a biome.

| Setting | Notes |
|---|---|
| Experiment | Any experiment the game knows, including modded ones (e.g. Kerbalism's) |
| Situation | SrfLanded, SrfSplashed, FlyingLow, FlyingHigh, InSpaceLow, InSpaceHigh |
| Body / biome | Optional |
| Deployed / Received | **Deployed**: running it is enough. **Received**: the science must be **recovered or transmitted** |

**Examples:**

- "Crew report from Mun orbit": Experiment `crewReport`, Situation `InSpaceLow`, body Mun.
- "Bring back a surface sample from Minmus": `surfaceSample`, `SrfLanded`, Minmus, **Received**.
- *Biome Field Report*: a crew report landed on Kerbin, with **Use Variables** docked setting the biome to a biome variable ("a Kerbin biome with science left").

**Good to know:**

- On airless bodies, "flying" situations don't exist: FlyingLow/FlyingHigh become InSpaceLow/InSpaceHigh (with a note in the export report). Situations that are impossible (splashed on a body with no ocean) are errors.
- Science counts from **any vessel** (it isn't tied to one vessel).
- With **Kerbalism**, experiments run over time and are transmitted gradually; Kerbalism reports completed science to the game in the normal way, so this objective still works.

> **Screenshot Placeholder – `node-science-experiment.png`:** The Science Experiment pane with an experiment, situation and
> biome selected, and Deployed/Received visible.

---

## Vessel Has Resource

*(CB)* The vessel carries at least (and optionally at most) an amount of a resource, or has that much **tank capacity** for it.

| Field | Default | Notes |
|---|---|---|
| Check | Amount | **Amount** on board, or **Capacity** |
| Resource | Ore | The resource's internal name: `LiquidFuel`, `Oxidizer`, `MonoPropellant`, `ElectricCharge`, `Ore`, `XenonGas`... (modded resources too) |
| Minimum | 1 | |
| Maximum (0 = no limit) | 0 | |

**Examples:**

- *Minmus Ore Delivery*: Land on Minmus → "Mine 400 Ore" (Amount, Ore, min 400) → Reach Orbit (Kerbin).
- *Kerbin Station Resupply*: "Carry 200 Monopropellant" on the supply ship.
- *Space Hotel*: "20,000 Electric Charge".
- "A fuel depot": Capacity, LiquidFuel, min 10000.

**Tip:** to make sure ore was mined *there* and not loaded on the pad, put the check **after** the landing in the chain, and consider adding a **New Vessel** check at launch.

---

## Resource Use Rate

*(CB)* The vessel **uses** (or, with negative values, **produces**) a resource at a rate per second.

| Field | Default | Notes |
|---|---|---|
| Resource | ElectricCharge | |
| Minimum use per second | 0.1 | Negative = production |
| Maximum use per second (0 = no limit) | 0 | |

**Examples:**

- "Run an ISRU": Resource `LiquidFuel`, minimum `-0.5` (producing at least 0.5/s).
- "Generate power": `ElectricCharge`, minimum `-5`.
