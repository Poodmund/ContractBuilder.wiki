Objectives about **where a vessel is**: on the ground, in the air, in orbit, at a waypoint, near another vessel. Most are in the **Location** category; Flight Conditions and a few stock ones (Flying Vessel) are under **Vessel**. Nodes marked *(CB)* are added by the Contract Builder; the others are stock Mission Builder nodes.

All of them have a **vessel picker**, except Specify Waypoint, which places a waypoint for Visit Waypoint objectives. See [Core Concepts: which vessel](Core-Concepts#which-vessel-is-an-objective-about).

| Node | In one line |
|---|---|
| [Landed Vessel / Splashed Vessel / Flying Vessel](#landed-vessel-splashed-vessel-flying-vessel) | The vessel is landed, splashed down or flying somewhere |
| [Specific Orbit](#specific-orbit) | Match an orbit drawn on the map; shown in the map in game |
| [Reach Orbit](#reach-orbit) *(CB)* | Orbit a body, with exactly the limits you set |
| [Reach Generated Orbit](#reach-generated-orbit) *(CB)* | Reach an orbit generated fresh for each offer |
| [Orbit Slot](#orbit-slot) *(CB)* | A set position in a circular orbit (evenly spaced satellites) |
| [SOI Reached](#soi-reached) | Enter a body's sphere of influence |
| [Reach Space](#reach-space) *(CB)* | Get above the atmosphere |
| [Reach Altitude](#reach-altitude) | Above or below an altitude (older projects; use Flight Conditions) |
| [Flight Conditions](#flight-conditions) *(CB)* | Altitude, speed, rate of climb, g-force and delta-v, all at once |
| [Go to](#go-to) | Land at a spot picked on the map |
| [Fly Through](#fly-through) | Fly through a volume of air picked on the map |
| [Visit Location](#visit-location) *(CB)* | Reach a named place, random spots near one or near a vessel, or random spots on a body |
| [Specify Waypoint](#specify-waypoint) *(CB)* | Not an objective: a waypoint on the map, for Visit Waypoint objectives (or just to mark a spot) |
| [Visit Waypoint](#visit-waypoint) *(CB)* | Reach the waypoint of a Specify Waypoint node (several objectives can share one) |
| [Test Distance](#test-distance) | Get close to another vessel or a location |
| [Plant Flag](#plant-flag) | Plant a flag |
| [Return Home](#return-home) *(CB)* | Land or splash down on Kerbin |
| [Orbital Survey](#orbital-survey) *(CB)* | Perform an orbital resource survey |

**Which orbit node?**

| You want... | Use |
|---|---|
| "Any orbit of Duna" or "Pe above 100 km, inclination under 5°" | **Reach Orbit** |
| A specific orbit you can picture and draw, shown in the player's map | **Specific Orbit** |
| Ranges rather than one exact orbit | **Reach Orbit** with Ap/Pe/inclination ranges |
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
- With Use Variables docked, the body and biome can come from variables (e.g. "land on a body you haven't landed on yet").
- In a chain, Landed locks once done, so taking off doesn't undo it.

### Related:

[Go to](#go-to) (a precise spot) · [Visit Location](#visit-location) (named and random spots) · [Return Home](#return-home)

---

## Specific Orbit

*Stock* (the Mission Builder's *Orbit* node, renamed). Shape an orbit in the editor's map view; the vessel must match it within the **accuracy** you set.

Exported as a **fixed orbit**, like the stock satellite contracts: the orbit is **drawn in the player's map view**, and the vessel must match its shape and orientation (apoapsis, periapsis, inclination, and where it's tilted) within **100 − accuracy %** (90% accuracy = within 10%). The export report shows the orbit and tolerance.

**Errors:** no orbit defined; an open (escape) orbit; periapsis below the surface.

**Tip:** for "any orbit with Pe above 100 km" or other loose limits, use [Reach Orbit](#reach-orbit): Specific Orbit asks for one particular orbit.

> **Screenshot Placeholder – `node-orbit-map.png`:** The stock Orbit node's map view with an orbit being shaped around Kerbin,
> and the accuracy slider visible.

---

## Reach Orbit

*(CB)* The vessel is in orbit around a body (or on a sub-orbital or escape path). **Every limit is optional**: set only what matters. With nothing set, any orbit around the body counts.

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

*(CB)* Contract Configurator **generates a new orbit** of the chosen type for each offer and draws it in the map view, like the stock satellite contracts. The vessel must reach it. The orbit can also be **worked out from an expression**, e.g. the orbit of a vessel the contract picked.

| Field | Default | Notes |
|---|---|---|
| Celestial body | Kerbin | A body or a Body variable |
| Orbit type | EQUATORIAL | EQUATORIAL, POLAR, STATIONARY, SYNCHRONOUS, KOLNIYA (Molniya), TUNDRA, RANDOM: generated for each offer. **EXPRESSION**: the orbit expression below |
| Orbit (expression) | | Only for EXPRESSION. An expression that gives an orbit, e.g. `@/relay.Orbit()` (a Vessel variable's orbit) or `CreateOrbit([sma, eccentricity, inclination, LAN, argument of periapsis, mean anomaly, epoch], body)` |
| Altitude spread (0-1) | 0.8 | How much the generated altitude can vary |
| Inclination spread (0-1) | 0.8 | Not for EQUATORIAL, POLAR or STATIONARY (Contract Configurator ignores it) |
| Eccentricity | 0 | Only for SYNCHRONOUS (Contract Configurator ignores it for the others) |
| Allowed deviation (%) | 10 | How closely the vessel must match |

The spreads, the eccentricity and the allowed deviation take a number or an expression, e.g. `Prestige() == Trivial ? 10 : 5` for an allowed deviation that's tighter for harder offers. The settings pane only shows the fields the orbit type uses.

**Example:** a repeatable "Position a satellite in a Molniya orbit of Kerbin" contract: Orbit type `KOLNIYA`, Repeatable on.

**Good to know:**

- With Use Variables docked, a body variable replaces the body the orbit is generated around (you can also pick a Body variable in *Celestial body* directly).

---

## Orbit Slot

*(CB)* The vessel is in a **circular orbit at a given position in it**, within tolerances. Perfect for evenly spaced satellites: slots at 0°, 120° and 240° make a three-satellite network.

When the contract is accepted, a small **marker** is spawned at each slot. The player can target it in the map view to plan the approach. Markers are removed when the contract ends. Markers in the same orbit share its period, so they keep their spacing.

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

**Example:** see the [Kerbin CommSat Network walkthrough](Template-Walkthroughs#kerbin-commsat-network-contract-vessels-and-orbit-slots): 3-hour orbit (about 1,586 km), slots at 0/120/240°, each on its own [Contract Vessel](Nodes-Contract-Setup#contract-vessel).

> **Screenshot Placeholder – `node-orbit-slot-map.png`:** In flight, the map view with the three slot markers around Kerbin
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

## Reach Space

*(CB)* The vessel reaches **space**: above the atmosphere of the body it's at (70 km on Kerbin). No fields besides the vessel.

**Example:** a first "reach space" contract: New Vessel → Reach Space → Return Home.

### Related:

[Flight Conditions](#flight-conditions) for a set altitude · [Requires: Career Record](Nodes-Requirements#requires-career-record) (ReachSpace) to offer a contract only after the player has reached space.

---

## Reach Altitude

*Stock.* The vessel is **above** or **below** an altitude (greater/less than only; "equal to" can't be exported).

**Example:** "Reach 18 km": greater than 18000.

**Older projects only:** the Contract Builder no longer offers this node in the sidebar ([Flight Conditions](#flight-conditions) does more). Projects and templates that already use it still open and export as before.

---

## Flight Conditions

*(CB, Vessel category)* The vessel meets **every condition you set, at the same moment**. Leave a field blank for no limit; set only what matters.

| Field | Notes |
|---|---|
| Celestial body | **Any**, a body, or a body variable |
| Situation | **Any**, Landed, Splashed, PreLaunch, Flying, SubOrbital, Orbiting, Escaping, LandedOrSplashed (either) |
| Min / Max altitude (m) | Blank = no limit. Above sea level can be negative |
| Altitude measured from | **SeaLevel**, or **Terrain** (the height above the ground below the vessel; can't be negative) |
| Min / Max speed (m/s) | |
| Speed relative to | **Surface**, **Orbit**, or **Automatic** (surface speed while landed, splashed or flying, orbital speed otherwise: Contract Configurator's own default) |
| Min / Max rate of climb (m/s) | Vertical speed: positive is climbing, negative is descending |
| Min / Max acceleration (g) | The g-force on the vessel |
| Min / Max delta-v (m/s) | The vessel's remaining delta-v |
| Delta-v measured | **Actual** (at the current air pressure), or **Vacuum** |
| Fail the contract if not met | Makes it a **rule for the whole contract**: the contract fails as soon as the conditions aren't met. Only on a Flight Conditions node with **no arrows**; the conditions must already hold when the contract is accepted |

At least one condition must be set. Numbers use a dot for decimals (`2.5`, `-5`).

**Examples:**

- **Gentle descent:** Situation Flying, Max altitude above Terrain `500`, Min rate of climb `-10` ("below 500 m and descending no faster than 10 m/s").
- **High-g test:** Min acceleration `4`, Max altitude `20000`.
- **Fuel to get home:** Body Mun, Situation Orbiting, Min delta-v (Vacuum) `1200`.
- **Supersonic, low:** Body Kerbin, Max altitude `3000`, Min speed `400` (Surface).
- **Speed limit for the whole contract:** no arrows, Max speed `300`, **Fail the contract if not met** on.

**Good to know:** the conditions are only checked together. To require one thing and *then* another (climb to 10 km, then come down slowly), chain two Flight Conditions nodes.

---

## Go to

*Stock.* The vessel **lands** at a spot picked on the map, within a radius, and (optionally) comes to a stop.

Exported as a waypoint at the spot, "be within *radius* horizontally", and "landed or splashed", with a maximum speed unless the speed check is off.

**Example:** the *KSC Flyover* template's "Land on the Runway": Go to at the runway, radius 1,200 m.

**With variables:** dock **Use Variables** and set Latitude/Longitude to Number variables, and the spot becomes random each offer (see [Use Variables](Nodes-Logic-and-Flow#use-variables)).

> **Screenshot Placeholder – `node-goto-map.png`:** The Go to node's map picker with a target area placed on the KSC runway.

---

## Fly Through

*Stock.* The vessel flies through a volume of air picked on the map.

Exported as a waypoint at the volume's centre with a distance equal to its radius. The altitude is converted to a height above the terrain, and a **cone becomes a sphere** around its centre.

**Example:** "Fly over the KSC at about 1,500 m": sphere radius 600 m at 1,500 m.

---

## Visit Location

*(CB)* Reach a **named place**, a **random spot near one** or **near a vessel**, or a **random spot anywhere on a body**, or visit **several** random spots, optionally as a route. Contract Configurator picks random spots when the contract is offered and marks them with waypoints.

The settings pane only shows the fields that matter for the choices made: pick a **Location** and the fields for it appear (the **Shown when** column). Values in hidden fields are kept, so switching back brings them back.

| Field | Shown when | Notes |
|---|---|---|
| Location | always | **KnownPlace**: a named site (the KSC, Island Airfield, anomalies...). **NearKnownPlace**: a random spot within a distance of it. **RandomOnBody**: anywhere on a body. **NearVessel**: a random spot within a distance of a vessel |
| Known place | KnownPlace, NearKnownPlace | Picked from the places the game knows (planet packs included) |
| Celestial body | RandomOnBody, NearVessel | The body to pick a spot on; for NearVessel, the body the vessel is on or above |
| Near vessel | NearVessel | A Contract Vessel or a vessel the contract spawns. The spot is picked once that vessel exists |
| Min / Max distance (km) | NearKnownPlace, NearVessel, or *Each one near the last* ticked | From the place or vessel; with *Each one near the last*, also between one waypoint and the next |
| Number of waypoints | not KnownPlace | Visit this many random spots, **in any order** (1-20). (Also shown for a KnownPlace set to more than 1, so it can be put back) |
| Each one near the last | not KnownPlace | With several waypoints: each is within the min/max distance of the one before, making a route |
| Altitude | not KnownPlace | **Ground**, **Altitude** (a height above the terrain), or **RandomAltitude** (within the atmosphere) |
| Height above the terrain (m) | Altitude is Altitude | |
| Allow spots on water | not KnownPlace | |
| Near the equator | RandomOnBody | |
| Must be landed there | always | Also requires being landed/splashed at the spot |
| How close (m, 0 = automatic) | always | Automatic: 500 m on the ground, more for high waypoints |
| Waypoint name(s) (optional) | always | Empty: Contract Configurator invents one. With several waypoints, separate names with commas, in order; one name is used for all |
| Show the waypoint | always | **Always** (from when the contract is offered), **AfterObjective** (once the objective picked under *Show after objective* is completed), or **Never** (hidden: the player has to find it) |
| Show after objective | Show the waypoint is AfterObjective | The objective whose completion shows the waypoint |
| Map icon | always | marker, report, thermometer, pressure, seismic, gravity, sample, eva, balloon, dish, vessel, runway, launchsite, ksc... |
| Show entering/leaving messages | always | Show a message on screen when the vessel comes within range of the waypoint, and when it leaves |

**Examples:**

- *Island Airfield Landing*: KnownPlace Island Airfield, Must be landed on, icon runway.
- *KSC Aerial Survey*: two NearKnownPlace points 5-30 km from the KSC at 1,500 m and 2,500 m.
- *Mun Site Survey*: RandomOnBody Mun, Must be landed on, then a crew report.
- *Crash site:* a Spawn Vessel (a landed probe, *Probe Wreck*) and Visit Location NearVessel *Probe Wreck*, 1-3 km, Must be landed there: land near the wreck.
- *Desert survey route:* NearKnownPlace Desert Airfield, 5 waypoints, Each one near the last, 2-6 km, Altitude 500 m: a flight path from the airfield.
- *Second leg:* a Visit Location with Show the waypoint AfterObjective, picking the first leg's objective, so the next site only appears once the first is done.

**Good to know:**

- With several waypoints, each stays ticked once reached; *Must be landed there* works with one waypoint only (use one Visit Location per site to land at each).
- *Show the waypoint* only changes what the map shows: the objective is still active from the start (in a chain, it's still the next step only when its turn comes).

**Visit Location or Go to?** Use **Go to** for a spot you pick on the map. Use **Visit Location** for a named place, or for spots chosen at random when the contract is offered.

---

## Specify Waypoint

*(CB)* One **waypoint on the map**, which [Visit Waypoint](#visit-waypoint) objectives pick. It isn't an objective and has no arrows: place it anywhere on the canvas. Several objectives can visit the same waypoint, other waypoints can be picked near it, and a waypoint can also just mark a spot (a hidden one is a place other waypoints are near). It isn't connected to anything. For a single visit, [Visit Location](Nodes-Location-and-Orbit#visit-location) does the waypoint and the visit in one node.

The settings pane shows the fields for the **Kind** and **Show the waypoint** picked.

| Field | Shown when | Notes |
|---|---|---|
| Waypoint name | always | On the map and in objectives. Empty: Contract Configurator invents one. Can use variables, e.g. `Site @/siteName` |
| Kind | always | **Fixed**: a latitude and longitude. **KnownPlace**: a named site (the KSC, Island Airfield, an anomaly...). **Random**: a random spot on a body. **RandomNear**: a random spot within a distance of another waypoint |
| Celestial body | not KnownPlace | None: the contract's target body |
| Body (expression, optional) | always | Instead of the body (or the known place's body), e.g. `@/base.CelestialBody()` |
| Latitude, Longitude | Fixed | Degrees, or expressions |
| Underwater | Fixed | The spot is under the water |
| Known place | KnownPlace | Picked from the places the game knows |
| Offset from it (x, y, z m, optional) | KnownPlace | Metres from the place's centre, e.g. a building at the KSC |
| Near waypoint | RandomNear | Another Specify Waypoint node |
| Near waypoint number (expression, optional) | RandomNear | Instead of the node: the waypoint's number (from 0, in the order the Specify Waypoint nodes were added) |
| Min. / Max. distance (m) | RandomNear | Numbers or expressions |
| Allow spots on water | Random, RandomNear | |
| Near the equator | Random | |
| Altitude (m) | always | Above the terrain: a number (0 = on the ground) or an expression such as `Random(1000, 5000)`. Empty: a random height |
| Map icon | always | marker, report, thermometer, pressure, seismic, gravity, sample, eva, balloon, dish, vessel, runway, launchsite, ksc... |
| Icon file (optional) | always | Instead of the icon: a texture from another mod, e.g. `ContractPacks/AnomalySurveyor/Icons/unknown`. The contract then needs that mod for the icon to show |
| Show the waypoint | always | **Always**, **AfterObjective** (once the objective picked below is completed), **Never** (hidden), or **Expression** (hidden while the expression below is true) |
| Show after objective | AfterObjective | |
| Hidden while | Expression | e.g. `@/stops < 3` |
| Waypoint list name (optional) | always | A name for the contract's list of waypoints, for expressions such as `@/Sites.Waypoints().First().Latitude()`. Specify Waypoint nodes that give one must give the same |

### Good to know

- Waypoints are numbered from 0 **in the order the Specify Waypoint nodes were added** (Visit Location, Go to and Fly Through waypoints come after them). The numbers only matter when you type one instead of picking a node.
- *Show the waypoint* only changes the map: Visit Waypoint objectives are active from the start, or when their turn comes in a chain.

### Related

[Visit Waypoint](#visit-waypoint) · [Visit Location](#visit-location)

---

## Visit Waypoint

*(CB)* Reach the waypoint made by a **[Specify Waypoint](#specify-waypoint)** node. Visit Location does a waypoint and its visit in one node; Visit Waypoint and Specify Waypoint split them, for when **several objectives visit the same waypoint** (out and back, or a tour that passes one spot twice), when waypoints are **near other waypoints**, or when a waypoint only **marks a spot** no objective visits. Imported contracts with waypoints get these two nodes.

| Field | Default | Notes |
|---|---|---|
| Waypoint | (none) | The Specify Waypoint node to reach |
| Waypoint number (expression, optional) | (empty) | Instead of picking a node: the waypoint's number, counting the Specify Waypoint nodes from 0 in the order they were added, e.g. `@/stop` or, in a [Repeat for Each](Nodes-Logic-and-Flow#repeat-for-each) over numbers, its name |
| How close (m, optional) | (empty) | A number or an expression. Empty: automatic (500 m on the ground, more for high waypoints) |
| How close across the ground (m, optional) | (empty) | Only the horizontal distance counts, at any height |
| Show entering/leaving messages | off | A message on screen when the vessel comes within range of the waypoint, and when it leaves |
| Hide the waypoint once reached | on | Off: it stays on the map (e.g. a waypoint visited again later) |

**Examples:**

- *There and back:* a Waypoint *Outpost* (Fixed, Mun, latitude and longitude), then Visit Waypoint *Outpost*, Return Home, and a second Visit Waypoint *Outpost* with *Hide the waypoint once reached* off on the first.
- *Flight course:* Waypoint *Start* (RandomNear the KSC's Waypoint, 1-5 km, altitude `Random(1000, 5000)`), then *Leg 1* RandomNear *Start*, shown after the Visit Waypoint for *Start*, and so on; a chain of Visit Waypoints flies the course.

---

## Test Distance

*Stock.* The vessel is **closer than** a distance to **another vessel** (a rendezvous) or to **a location**. Only "closer than" can be exported.

| From → To | Exported as |
|---|---|
| Vessel → Vessel | A rendezvous within the distance. Either vessel can be a Contract Vessel or a spawned vessel |
| Vessel → Location | A waypoint and "get within the distance of it" |

**Example:** *Kerbin Station Resupply*: from Contract vessel **Supply Ship** to Contract vessel **Kerbin Station**, closer than 200 m.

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

### Related:

[Requires: Orbital Survey](Nodes-Requirements#requires-orbital-survey) for "mining" contracts offered after a survey.
