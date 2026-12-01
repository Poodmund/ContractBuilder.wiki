# Location and Orbit Nodes

Objectives about **where a vessel is**: on the ground, in the air, in orbit, at a waypoint, near another vessel.
Most are in the **Location** category; a few stock ones (Flying Vessel) are under **Vessel**. Nodes marked *(CB)*
are added by the Contract Builder; the others are stock Mission Builder nodes.

All of them have a **vessel picker**. See [Core Concepts: which vessel](Core-Concepts#which-vessel-is-an-objective-about).

| Node | In one line |
|---|---|
| [Landed Vessel / Splashed Vessel / Flying Vessel](#landed-vessel-splashed-vessel-flying-vessel) | The vessel is landed, splashed down or flying somewhere |
| [Specific Orbit](#specific-orbit) | Match an orbit drawn on the map (approximate) |
| [Reach Orbit](#reach-orbit) *(CB)* | Orbit a body, with exactly the limits you set |
| [Reach Generated Orbit](#reach-generated-orbit) *(CB)* | Reach an orbit generated fresh for each offer |
| [Orbit Slot](#orbit-slot) *(CB)* | A set position in a circular orbit (evenly spaced satellites) |
| [SOI Reached](#soi-reached) | Enter a body's sphere of influence |
| [Reach Altitude](#reach-altitude) | Above or below an altitude |
| [Go to](#go-to) | Land at a spot picked on the map |
| [Fly Through](#fly-through) | Fly through a volume of air picked on the map |
| [Visit Location](#visit-location) *(CB)* | Reach a named place, a random spot near one, or a random spot on a body |
| [Test Distance](#test-distance) | Get close to another vessel or a location |
| [Plant Flag](#plant-flag) | Plant a flag |
| [Return Home](#return-home) *(CB)* | Land or splash down on Kerbin |
| [Orbital Survey](#orbital-survey) *(CB)* | Perform an orbital resource survey |

**Which orbit node?**

| You want... | Use |
|---|---|
| "Any orbit of Duna" or "Pe above 100 km, inclination under 5°" | **Reach Orbit** |
| A specific orbit you can picture and draw | **Specific Orbit** (approximate) or Reach Orbit with Ap/Pe/inclination ranges |
| A different orbit each time, shown in the map (stock satellite contracts) | **Reach Generated Orbit** |
| Satellites evenly spaced in one orbit | **Orbit Slot** |

---

## Landed Vessel, Splashed Vessel, Flying Vessel

*Stock.* The vessel is **landed**, **splashed down**, or **flying** (in an atmosphere).

| Setting | Options |
|---|---|
| Vessel | Picker |
| Location | **Any**, a **body**, a **biome** of a body, or an **area** picked on the map |

An **area** becomes a waypoint the vessel must be at, shown on the map. "At the launch site" isn't supported.

**Example:** "Land in the Mun's Midlands biome": Landed Vessel, location biome Mun → Midlands.

**Good to know:**

- The export checks that the situation is possible: flying needs an atmosphere, splashing needs an ocean.
- With Use Variables docked, the body and biome can come from variables (e.g. "land on a body you haven't landed on
  yet").
- In a chain, Landed locks once done, so taking off doesn't undo it.

**Related:** [Go to](#go-to) (a precise spot), [Visit Location](#visit-location) (named and random spots),
[Return Home](#return-home)

---

## Specific Orbit

*Stock* (the Mission Builder's *Orbit* node, renamed). Shape an orbit in the editor's map view; the vessel must match it within the **accuracy** you set.

The export turns the shape into ranges for apoapsis, periapsis and inclination, derived from the accuracy %. This
is an **approximation** of the Mission Builder's matching; the export report notes it.

**Errors:** no orbit defined; an open (escape) orbit; periapsis below the surface.

**Tip:** if you know the numbers you want, [Reach Orbit](#reach-orbit) is more precise and easier to read.

> 📷 **Screenshot – `node-orbit-map.png`:** The stock Orbit node's map view with an orbit being shaped around Kerbin,
> and the accuracy slider visible.

---

## Reach Orbit

*(CB)* The vessel is in orbit around a body (or on a sub-orbital or escape path). **Every limit is optional**: set
only what matters. With nothing set, any orbit around the body counts.

| Field | Notes |
|---|---|
| Celestial body | |
| Situation | **Orbiting**, **SubOrbital**, **Escaping** |
| Min / Max apoapsis, Min / Max periapsis (m) | 0 = any |
| Min / Max altitude (m) | The vessel's *current* altitude |
| Min / Max inclination (°) | |
| Min / Max eccentricity | |
| Min / Max argument of periapsis (°) | |
| Min / Max period (minutes) | |

**Examples:**

- "Polar orbit of Kerbin": Min inclination `80`, Max inclination `100`.
- "Keostationary" (as in the *Keostationary Orbit* template): Min periapsis `2860000`, Max apoapsis `2865000`.
- "Any orbit of Duna": just the body.

**Errors:** a minimum above its maximum, negative limits, values out of range.

---

## Reach Generated Orbit

*(CB)* Contract Configurator **generates a new orbit** of the chosen type for each offer and draws it in the map
view, like the stock satellite contracts. The vessel must reach it.

| Field | Default | Notes |
|---|---|---|
| Celestial body | Kerbin | |
| Orbit type | EQUATORIAL | EQUATORIAL, POLAR, STATIONARY, SYNCHRONOUS, KOLNIYA (Molniya), TUNDRA, RANDOM |
| Altitude spread (0-1) | 0.8 | How much the generated altitude can vary |
| Inclination spread (0-1) | 0.8 | |
| Eccentricity | 0 | |
| Allowed deviation (%) | 10 | How closely the vessel must match |

**Example:** a repeatable "Position a satellite in a Molniya orbit of Kerbin" contract: Orbit type `KOLNIYA`,
Repeatable on.

---

## Orbit Slot

*(CB)* The vessel is in a **circular orbit at a given position in it**, within tolerances. Perfect for evenly spaced
satellites: slots at 0°, 120° and 240° make a three-satellite network.

When the contract is accepted, a small **marker** is spawned at each slot. The player can target it in the map view
to plan the approach. Markers are removed when the contract ends. Markers in the same orbit share its period, so
they keep their spacing.

| Field | Default | Notes |
|---|---|---|
| Celestial body | Kerbin | Must be a fixed body, not a variable |
| Orbit size set by | Period | **Period** (altitude worked out from it) or **Altitude** |
| Orbital period (minutes) | 180 | E.g. 180 for a 3-hour orbit |
| Altitude (km) | 1000 | When set by altitude |
| Altitude tolerance (± km) | 25 | How far Pe and Ap may be from the target. Also sets the allowed period range |
| Inclination (°) / tolerance | 0 / 1 | |
| Longitude of ascending node (°) | 0 | Only matters for inclined orbits |
| Position in orbit (°) | 0 | Space N slots 360/N apart |
| Position tolerance (± °) | 5 | How far ahead of or behind the slot still counts |
| Slot marker name | Orbit Slot A | **Each slot needs its own name** |

**Example:** see the
[Kerbin CommSat Network walkthrough](Template-Walkthroughs#kerbin-commsat-network-contract-vessels-and-orbit-slots):
3-hour orbit (about 1,586 km), slots at 0/120/240°, each on its own [Contract Vessel](Nodes-Contract-Setup#contract-vessel).

> 📷 **Screenshot – `node-orbit-slot-map.png`:** In flight, the map view with the three slot markers around Kerbin
> and one targeted, showing the closest-approach markers.

**Good to know:**

- Combine one Orbit Slot per satellite with a **Contract Vessel** per satellite, or one craft could claim every slot.
- If Kerbin's "maximum persistent debris" setting is 0, the game may clear the markers.
- With a 5° tolerance at about 1,586 km, the vessel must be within about 190 km of its marker.

---

## SOI Reached

*Stock.* The vessel enters a body's sphere of influence. Use it for flybys.

**Example:** the *Grand Tour* template: one SOI Reached branch per planet under an All Of (same vessel).

---

## Reach Altitude

*Stock.* The vessel is **above** or **below** an altitude (greater/less than only; "equal to" can't be exported).

**Example:** "Reach 18 km": greater than 18000.

---

## Go to

*Stock.* The vessel **lands** at a spot picked on the map, within a radius, and (optionally) comes to a stop.

Exported as a waypoint at the spot, "be within *radius* horizontally", and "landed or splashed", with a maximum
speed unless the speed check is off.

**Example:** the *KSC Flyover* template's "Land on the Runway": Go to at the runway, radius 1,200 m.

**With variables:** dock **Use Variables** and set Latitude/Longitude to Number variables, and the spot becomes
random each offer (see [Use Variables](Nodes-Contract-Setup#use-variables)).

> 📷 **Screenshot – `node-goto-map.png`:** The Go to node's map picker with a target area placed on the KSC runway.

---

## Fly Through

*Stock.* The vessel flies through a volume of air picked on the map.

Exported as a waypoint at the volume's centre with a distance equal to its radius. The altitude is converted to a
height above the terrain, and a **cone becomes a sphere** around its centre.

**Example:** "Fly over the KSC at about 1,500 m": sphere radius 600 m at 1,500 m.

---

## Visit Location

*(CB)* Reach a **named place**, a **random spot near one**, or a **random spot anywhere on a body**. Contract
Configurator picks random spots when the contract is offered and marks them with a waypoint.

| Field | Notes |
|---|---|
| Location | **KnownPlace**: a named site (the KSC, Island Airfield, anomalies...). **NearKnownPlace**: a random spot within a distance of it. **RandomOnBody**: anywhere on a body |
| Known place | Picked from the places the game knows (planet packs included) |
| Celestial body | For RandomOnBody |
| Min / Max distance from the place (km) | For NearKnownPlace |
| Altitude | **Ground**, **Altitude** (a height above the terrain), or **RandomAltitude** (within the atmosphere) |
| Height above the terrain (m) | For Altitude |
| Allow spots on water | |
| Near the equator | RandomOnBody only |
| Must be landed there | Also requires being landed/splashed at the spot |
| How close (m, 0 = automatic) | Automatic: 500 m on the ground, more for high waypoints |
| Waypoint name (optional) | Empty: Contract Configurator invents one |
| Map icon | marker, report, thermometer, pressure, seismic, gravity, sample, eva, balloon, dish, vessel, runway, launchsite, ksc... |

**Examples:**

- *Island Airfield Landing*: KnownPlace Island Airfield, Must be landed on, icon runway.
- *KSC Aerial Survey*: two NearKnownPlace points 5-30 km from the KSC at 1,500 m and 2,500 m.
- *Mun Site Survey*: RandomOnBody Mun, Must be landed on, then a crew report.

**Visit Location or Go to?** Use **Go to** for a spot you pick on the map. Use **Visit Location** for a named place,
or for spots chosen at random when the contract is offered.

---

## Test Distance

*Stock.* The vessel is **closer than** a distance to **another vessel** (a rendezvous) or to **a location**.
Only "closer than" can be exported.

| From → To | Exported as |
|---|---|
| Vessel → Vessel | A rendezvous within the distance. Either vessel can be a Contract Vessel or a spawned vessel |
| Vessel → Location | A waypoint and "get within the distance of it" |

**Example:** *Kerbin Station Resupply*: from Contract vessel **Supply Ship** to Contract vessel **Kerbin Station**,
closer than 200 m.

**Errors:** both vessels are your own vessel; both are the same contract vessel; no location set.

---

## Plant Flag

*Stock.* Plant a flag on **any** body, or on a specific body. Biome and area locations aren't supported.

**Example:** a bonus objective: unconnected Plant Flag (Mun) with Objective Options → Optional, +15,000 funds.

---

## Return Home

*(CB)* The vessel returns to Kerbin and lands or splashes down. Usually the last step before a recovery.

**Example:** `... → Return Home → Kerbal Recovery (Jedmund Kerman)`.

---

## Orbital Survey

*(CB)* The vessel performs an orbital resource survey of a body (with a survey scanner).

**Related:** [Requires: Orbital Survey](Nodes-Requirements#requires-orbital-survey) for "mining" contracts offered
after a survey.
