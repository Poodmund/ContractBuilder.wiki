# Kerbalism Nodes

**Category: Kerbalism.** These nodes appear only when
[Kerbalism](https://github.com/Kerbalism/Kerbalism) is installed.

Kerbalism doesn't add its own Contract Configurator objectives (its own contracts work differently), so the
Contract Builder builds these from **standard Contract Configurator objectives** with Kerbalism's numbers. Contracts
using them are exported to load **only in games with Kerbalism**.

| Node | In one line |
|---|---|
| [Kerbalism: Supplies](#kerbalism-supplies) | Enough Food, Water and Oxygen for a crew for a number of days |
| [Kerbalism: Has Facility](#kerbalism-has-facility) | Parts with a greenhouse, laboratory, sickbay, habitat... |
| [Kerbalism: Radiation Zone](#kerbalism-radiation-zone) | Orbit inside a radiation belt, or cross the heliopause |
| [Kerbalism: Crewed Stay](#kerbalism-crewed-stay) | Keep a crew in orbit (or landed) for a number of days without a break |

The six *Kerbalism -* templates rebuild Kerbalism's own contracts (crewed orbit, radiation belt, heliopause, space
harvest, space analysis) plus a Mun expedition.

---

## Kerbalism: Supplies

The vessel carries enough **Food**, **Water** and **Oxygen** (tick which) for a number of Kerbals for a number of
days.

| Field | Default |
|---|---|
| Crew | 1 |
| Days | 30 (game days) |
| Food / Water / Oxygen | all on |

The amounts use **Kerbalism's Default profile** rates and the game's day length (6 hours on Kerbin time). For one
Kerbal for 30 days that's about 7.9 Food, 4.1 Water and 1,117 Oxygen. The objective's text shows the amounts.

**Example:** *Kerbalism - Mun Expedition*: Supplies for 3 Kerbals for 20 days → Land on the Mun → Crewed Stay 5 days
→ Return Home.

**Good to know:** other Kerbalism profiles, or recyclers and greenhouses on board, change what a crew really needs.
The export report reminds you.

---

## Kerbalism: Has Facility

The vessel has at least a number of parts with a Kerbalism facility.

| Facility | Kerbalism part module |
|---|---|
| Greenhouse | Grows food |
| Laboratory | Sample analysis |
| Sickbay | |
| Habitat | |
| GravityRing | |
| Harvester | |
| PassiveShield / Emitter | Radiation shielding |
| HardDrive | Data storage |
| Experiment | Kerbalism experiments |
| ProcessController | Life support processes (scrubbers, recyclers...) |

**Example:** *Kerbalism - Orbital Greenhouse*: A Greenhouse on Board → 15 Days in Orbit of Kerbin.

---

## Kerbalism: Radiation Zone

The vessel is in one of Kerbalism's radiation zones (from Kerbalism's default radiation config for the stock system).

| Zone | Exported as |
|---|---|
| KerbinInnerBelt | An orbit of Kerbin with periapsis ≥ 260 km, apoapsis ≤ 380 km, inclination ≤ 10° |
| KerbinOuterBelt | The same with 1,600-2,400 km |
| Heliopause | Reach 1,250 Sun radii (about 327 Gm) from the Sun |

**Example:** *Kerbalism - Radiation Belt* (a probe is wise: the belt is dangerous for crews) and *Kerbalism - Beyond
the Heliopause*.

**Good to know:** planet packs, or other radiation configs, move the zones. The belts are only known for Kerbin.

---

## Kerbalism: Crewed Stay

A vessel with at least a number of crew stays **in orbit of**, **landed on**, or **anywhere near** (in the sphere of
influence of) a body for a number of days **without a break**.

| Field | Default |
|---|---|
| Celestial body | Kerbin |
| Situation | Orbiting (Orbiting, Landed, Anywhere) |
| Crew (at least) | 1 |
| Days | 30 |

**How it works:** "has the crew" and "is in the situation" must both stay true for the whole time. If either stops
(the crew leaves, the vessel de-orbits), the timer starts again. The time counts in the background: the player can
switch vessels, go to the Space Center, or time-warp.

**Example:** *Kerbalism - Thirty Days in Orbit*: Supplies for 30 days → 30 Days in Orbit of Kerbin.

> 📷 **Screenshot – `kerbalism-crewed-stay-progress.png`:** The contract window in flight showing the Crewed Stay
> objective with its remaining time counting down.
