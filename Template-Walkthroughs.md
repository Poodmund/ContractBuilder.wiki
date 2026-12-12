The Contract Builder ships with **52 example templates** (Open → **Example Templates**). Each is a complete contract you can open, study, export and play. Saving one makes **your own copy** under My Contracts; the template itself never changes, so experiment freely.

This page walks through the templates that teach the most, roughly from simple to advanced, and ends with a table of all 52.

> **Templates for mods** (SCANsat, RemoteTech, Kerbalism) are only listed when that mod is installed.

**How to study a template:**

1. Open it and look at the graph from left to right: Start, then the chain of objectives.
2. Click each node and read its settings pane. The node's title is what the player sees.
3. Look at the **unconnected** nodes to the left/below: Contract Settings, requirements, variables, contract vessels.
4. Click **Contract Validation Report** to see the notes the export would give.
5. Export it, then open the `.cfg` it wrote (see [Under the Hood](Advanced-Under-the-Hood)) to see the result.

---

## Explore the Mun: a simple chain

**Teaches:** arrows mean "then"; a requirement; Objective Options.

```
Start ──► Reach the Mun ──► Orbit the Mun ──► Land on the Mun ──► Return Home
                            [Objective Options: own text, +8,000 funds]

Requires: Body Milestone (Orbit, Kerbin)        ← not connected to anything
```

- Each arrow is "and then". Once a step is done it **locks**, so leaving orbit to land doesn't undo "Orbit the Mun", and taking off doesn't undo the landing.
- The **Objective Options** node is *docked* onto "Orbit the Mun" to give that step its own text ("Enter a stable orbit around the Mun") and its own payout.
- The **requirement** isn't connected to anything: requirements apply to the whole contract, deciding when it's offered.

**Try:** dock a second Objective Options onto "Land on the Mun" with a completion message, then export and check the `.cfg` to see both.

---

## Grand Tour: All Of with one vessel

**Teaches:** the **All Of** logic group, *Same vessel for all*, and rejoining at one node.

```
Start ──► Orbit Kerbin ──► All Of (same vessel) ──┬─► Fly Past Moho ──┐
                                                  ├─► Fly Past Eve  ──┤
                                                  ├─► ...           ──┼──► Return Home
                                                  └─► Fly Past Eeloo ─┘
```

- **All Of** = every branch, in any order. All branches **rejoin** at one node (Return Home), which comes after the group.
- **Same vessel for all** (on): one vessel must do every flyby. With it off, different vessels could do different flybys. (Return Home is set to Active Vessel, so any vessel coming home counts; to insist on the same one, use a Contract Vessel, as explained in [Vessel Tracking](Advanced-Vessel-Tracking).)
- The requirement *Body Milestone: Orbit Jool* keeps it from being offered too early.

![The Grand Tour graph showing the All Of node fanning out to six SOI Reached nodes that rejoin at Return Home.](images/walk-grand-tour.png)

**Related:** [Logic groups](Nodes-Logic-and-Flow#the-logic-groups), [Vessel Tracking](Advanced-Vessel-Tracking)

---

## Kerbin CommSat Network: contract vessels and orbit slots

**Teaches:** **Contract Vessel** nodes, **Orbit Slot**, and **nested All Of groups**: the standard pattern for "build N separate things".

**The problem:** "put three relay satellites in orbit" with just objectives would let **one** satellite count three times. The solution is to give each satellite a name.

```
Contract Vessel: CommSat I     Contract Vessel: CommSat II     Contract Vessel: CommSat III

Start ──► All Of (Same vessel OFF) ──┬─► All Of "CommSat I"  (same vessel) ─┬─► CommSat I in Its Slot (0°)    ─┐
                                     │                                      ├─► CommSat I Relay Antenna       ─┤
                                     │                                      └─► CommSat I Set as a Relay      ─┤
                                     ├─► All Of "CommSat II" (same vessel)  ─► ... slot at 120° ...           ─┼─► Message Inbox
                                     └─► All Of "CommSat III" (same vessel) ─► ... slot at 240° ...           ─┘   "Network complete"
```

- Three **Contract Vessel** nodes (CommSat I, II, III), not connected to anything. Each satellite's three objectives pick **Contract vessel: CommSat N** in their vessel picker.
- *Different from the other contract vessels* (on by default) stops one craft being two satellites.
- Each satellite's objectives sit in their own **All Of (same vessel)** group, so the slot, antenna and type must be one craft. The **outer All Of** has *Same vessel* **off**, since the three groups are *different* vessels, launched in any order.
- **Orbit Slot**: 180-minute period (about 1,586 km), ±25 km, phases 0°, 120°, 240°, ±5°. Each slot spawns a marker the player can target in the map view.

![The full CommSat graph: the outer All Of, the three inner All Of groups, and the three Contract Vessel nodes on the left.](images/walk-commsat-graph.png)

![In game, the contract in the Contracts app with CommSat I completed and CommSat II partially done.](images/walk-commsat-ingame.png)

**Variations:**

- *RemoteTech - Three-Satellite Network* is the same structure with RemoteTech objectives, plus **Connected to Vessel** linking CommSat II to I and III to II.
- For a four-satellite contract, add one Contract Vessel and its group, and set phases 0°, 90°, 180°, and 270°.

---

## Kerbin Station Core and Resupply: a vessel shared between contracts

**Teaches:** a follow-up contract about a vessel from an earlier contract.

**Kerbin Station Core** has a Contract Vessel *Kerbin Station* (Identified by: **This contract**) and an All Of (same vessel) of: New Vessel, Room for 6 Crew, 2 Docking Ports, Orbit Kerbin (150-500 km), Set as a Station. When the contract completes, Contract Configurator remembers which vessel is *Kerbin Station*.

**Kerbin Station Resupply** (repeatable) has:

- Contract Vessel *Kerbin Station*, Identified by **An earlier contract**: this contract is only offered **while that vessel exists**.
- Contract Vessel *Supply Ship* (This contract).
- All Of (same vessel, Supply Ship): New Vessel, Carry 200 Monopropellant.
- Then **Test Distance**: from *Supply Ship* to *Kerbin Station*, closer than 200 m.

```
Start ──► All Of (Supply Ship) ──┬─► New Vessel           ─┐
                                 └─► Carry 200 Monoprop   ─┴─► Rendezvous with Kerbin Station (< 200 m)
```

**Good to know:** the name must match **exactly** in both contracts. If the station is destroyed, Resupply stops being offered.

**Related:** [Contract Vessel](Nodes-Contract-Setup#contract-vessel), [Contract Chains](Advanced-Contract-Chains)

---

## Uncharted Landing: variables

**Teaches:** **Contract Variable** with a body preset, **Use Variables**, `@/name` in texts, and the generic title.

- A **Contract Variable** `target`: Body, preset **Orbited, not landed on**, uniqueness **Not while active** (so two offers don't pick the same body). Generic text: *an uncharted world*.
- **Landed Vessel** (body set to the Mun in the editor), with **Use Variables** docked onto it: body variable `@/target`. The export replaces the Mun with the variable.
- The contract's title is `Uncharted Landing: @/target` and the description and synopsis use `@/target`. In game the player sees "Uncharted Landing: Duna" (if Duna was an eligible option for contract generation).
- Contract Settings' target body is `@/target`, so the agency and rewards scale with the picked body.

```
Contract Variable: target = a body orbited but not landed on

Start ──► Land on @/target ──► Return Home
          [Use Variables: body = @/target]
```

**Why a generic title?** Contract Configurator needs a fixed title for when the variable can't be worked out (for example, no body qualifies yet). The Contract Builder fills it in for you from the generic text; you can override it in Contract Settings.

![The Contract Variable pane for `target` (Body, Preset, Orbited not landed on) next to the Use Variables node docked onto the landing.](images/walk-uncharted-variable.png)

**Related:** [Contract Variable](Nodes-Contract-Setup#contract-variable), [Use Variables](Nodes-Logic-and-Flow#use-variables), [Variables and Expressions](Advanced-Variables-and-Expressions)

---

## Biome Field Report and Moon Flyby: more variables

**Biome Field Report:** a **Biome** variable `site` (preset **With science left**, on Kerbin). A **Collect Science** objective (crew report, landed on Kerbin, recovered or transmitted) has its **Biome** set to `@/site`, picked from the Biome list, where variables are listed too. The title is `Biome Field Report: @/site`.

**Moon Flyby:** a variable `moon` set to **One contract each** with the values `Mun, Minmus`. One project becomes **two contracts**, "Moon Flyby: Mun" and "Moon Flyby: Minmus", each offered and completed separately. SOI Reached has Use Variables: body `@/moon`.

![Mission Control offering both Moon Flyby contracts at once.](images/walk-moon-flyby-mc.png)

---

## Weather Satellite and Weather Network Bonus: counters

**Teaches:** **Change Counter** and **Requires: Counter**, the simplest way to link contracts.

**Weather Satellite** (repeatable):

```
Start ──► Polar Orbit of Kerbin ──► Change Counter (weatherSatellites +1)

Requires: Counter  weatherSatellites  Below 3
```

Every time the orbit is reached, `weatherSatellites` goes up by 1. Once it reaches 3, the contract is no longer offered.

**Weather Network Bonus:**

```
Start ──► Relay in Keostationary Orbit ──► A Relay Antenna

Requires: Counter  weatherSatellites  At least 3
```

It appears once three satellites are up, without referring to the Weather Satellite contract at all. Any contract (yours or someone else's) could add to the same counter.

![The Change Counter node's pane (weatherSatellites, Add, 1) beside the Requires: Counter pane (weatherSatellites, Below, 3).](images/walk-weather-counter.png)

**Related:** [Change Counter](Nodes-Actions-and-Effects#change-counter), [Requires: Counter](Nodes-Requirements#requires-counter), [Contract Chains](Advanced-Contract-Chains)

---

## Rescue from Kerbin Orbit: a stranded Kerbal

**Teaches:** Spawn Kerbal, Contract Kerbals, Kerbal Recovery.

- *Lodrin Kerman* is added to the Start node's **Contract Kerbals** roster.
- **Spawn Kerbal** (Lodrin, **Stranded**, 120 km orbit) is connected straight after Start, so Lodrin appears when the contract is accepted.
- **Kerbal Recovery** (Lodrin): bring them home. Being *stranded*, Lodrin isn't the player's to control until picked up, and joins the crew once recovered.

```
Start ──► Spawn Kerbal: Lodrin (stranded, orbit) ──► Bring Lodrin Home (Kerbal Recovery)
```

---

## Kerbin Moons Tour: repeating objectives over a list

One vessel orbits every moon of Kerbin, and any vessel takes a temperature scan in space near each one.

| Node | Settings | Purpose |
|---|---|---|
| Contract Variable `moons` | Other, `List<CelestialBody>`, Expression `HomeWorld().Children()` | The moons, worked out when the contract is offered (so planet packs work too) |
| Contract Variable `moonCount` | WholeNumber, Expression `@/moons.Count()` | |
| Contract Settings | Reward funds `15000 * moonCount`, tag `moon-tour` | The reward grows with the number of moons; the tag is what Minmus Prospecting Survey looks for |
| Requires: Expression | `HomeWorld().Children().Count() > 0` | Only offered when there are moons |

```
Start ──► Orbit Each Moon  [Repeat for Each: Bodies, Expression @/moons, SameVessel, "Orbit @moon"]
      ──► Scan Each Moon   [Repeat for Each: the same list, AnyVessel, "Temperature scan in space near @moon"]
      ──► Dialog Box (Wernher, thumbs up)
```

- **SameVessel** makes one vessel do every copy, like a grand tour; **AnyVessel** makes each copy its own objective.
- **Rewards:** Objective Options on the SameVessel objective pay once; on the AnyVessel objective they pay for each moon.

## Minmus Prospecting Survey: waypoints and timers

An orbital survey picks out a random landing zone; three survey sites appear around it once you get there.

```
Start [Dialog Box briefing] ──► Survey Minmus from Orbit (Orbital Survey)
      ──► Reach the Landing Zone (Visit Waypoint)
      ──► At Least N (2 of 3, same vessel) [Objective Options: +10,000 funds]
             ├─ Survey Site A (Visit Waypoint)
             ├─ Survey Site B
             └─ Survey Site C
      ──► Drill 50 Units of Ore ──► Dialog Box
```

- **Specify Waypoint** nodes (unconnected): *Landing Zone* is Random on Minmus, shown after the orbital survey; the three sites are RandomNear the landing zone (1.5 to 4 km), shown after *Reach the Landing Zone*.
- **Countdown** (unconnected): 120 days from the next launch. Docked onto it: Objective Options with *Docked actions happen when it* **Fails**, and a Dialog Box "Out of time", which only appears if time runs out.
- **Mission Clock** (unconnected): starts when the landing zone is reached and stops when the Ore is drilled, so the player sees their time on the surface.
- **Reward:** `60000 + siteBonus`, where `siteBonus` is a WholeNumber variable, Range 10,000 to 25,000.
- **Requirements:** a Requirement Group (Any Of) holding Requires: Contract (ByTag `moon-tour`) and Requires: Body Milestone (Landing, Minmus): offered after the Kerbin Moons Tour **or** a Minmus landing. Plus Requires: Funds (50,000).

## Orbital Salvage: spawned vessels and docking

The old relay satellite KR-7 drifts in a 250 km orbit. Launch a tug, meet it, dock with it and bring it home.

| Node | Settings | Purpose |
|---|---|---|
| Spawn Vessel *Derelict KR-7* | Creator Built, from the craft in the template's `Ships\VAB` folder, 250 km orbit | Docked onto Start, so it appears when the contract is accepted |
| Spawn Options (KR-7) | Belongs to NotPlayer, type Probe | A derelict the player can't control yet |
| Spawn Vessel *Loose Fuel Tank* | Player Built, same orbit a little ahead | |
| Spawn Options (fuel tank) | Just this part `fuelTankSmallFlat`, NotPlayer, type Debris | No craft file needed |
| Experimental Part | `dockingPort2`, taken back when the contract ends | Lends the Clamp-O-Tron for the job |
| Contract Vessel *Salvage Tug* | This contract | The player's tug |
| Contract Vessel *Salvage Stack* | Identified by Docking: *Dock with KR-7* | The tug and KR-7 once docked |

```
Start ──► All Of "Launch a salvage tug" (Salvage Tug)
             ├─ New Vessel
             ├─ A Docking Port      (Vessel Has Parts, ModuleDockingNode)
             └─ An Engineer Aboard  (Vessel Has Astronauts)
      ──► Rendezvous with KR-7 (Test Distance, Salvage Tug to KR-7, under 100 m) [Change Vessel Ownership: KR-7 is yours]
      ──► Dock with KR-7 (Docking, Salvage Tug with KR-7)
      ──► Bring KR-7 Home (Return Home, Salvage Stack) [Unlock Part: GrapplingDevice]
      ──► Message Inbox
```

- **Change Vessel Ownership** happens at the rendezvous, so the player can switch to KR-7 and point its docking port at the tug.
- **Optional bonus:** *Deorbit the Loose Fuel Tank* (Destroy Target), unconnected, with Objective Options → Optional, +15,000 funds.
- **Failure:** Start → *Salvage Tug Lost* (Vessel Lost, Salvage Tug), marked as a **Fail** end, with Objective Options text "Don't lose the salvage tug".

## KSC Air Race: a course of gates

Fly three gates off the KSC coast, make a low pass and land at the KSC or the Island Airfield. Repeatable, with a new course each time.

```
Start ──► None Of "Race rules"
             ├─ Climb above 3,000 m (Flight Conditions)
             └─ Ditch in the Sea (Splashed Vessel)
      ──► Fly Through Gate 1 (Visit Waypoint, 300 m)
      ──► All Of "Fly the course without staging" (same vessel)
             ├─ Gate 2 ──► Gate 3 ──► Low Pass (Flight Conditions: under 100 m above the terrain, 150 m/s or faster)
             └─ No Staging [Objective Options: Once complete KeepUpdating]
      ──► Any Of "Land at the KSC or the Island Airfield"
             ├─ Land at the KSC (Visit Location, known place, must be landed)
             └─ Land at the Island Airfield
      ──► Dialog Box (the pilot's portrait: Picture CrewMember)
```

- **Gates:** *Gate 1* is Fixed at 800 m. *Gate 2* is RandomNear *Gate 1* (4 to 7 km) at `Random(600, 1500)` m, shown after Gate 1 is passed; *Gate 3* the same from Gate 2.
- **None Of** is a rule, not a step: it counts as done straight away, and doing any of its branches, with any vessel, fails the contract.
- **No Staging** in the All Of only starts watching after Gate 1, so the player can stage to start their engines on the runway. *KeepUpdating* keeps it watching once it's complete.
- **Countdown** (0.2 days, about 70 minutes, from the next launch) and **Mission Clock** *Race Time* (from the next launch to completion), both unconnected.
- **Requires: Career Record** RunwayLanding.

---

## Mun Rescue Expedition: the showcase

The most complex template, and a good reference for combining everything. **Jedmund Kerman** has crashed somewhere within about 10 km of 2° N, 25° E on the Mun.

![The whole Mun Rescue Expedition graph, zoomed out, with the four stages (launch check, landing, work on the Mun, return) visible from left to right.](images/walk-mun-rescue-full.png)

### The setup (unconnected nodes)

| Node | Settings | Purpose |
|---|---|---|
| Contract Variable `rescueLat` | Number, Range -1 to 5 | Jedmund's latitude, random per offer |
| Contract Variable `rescueLon` | Number, Range 22 to 28 | Jedmund's longitude |
| Contract Variable `sampleLat`, `sampleLon` | Same ranges | The science site |
| Requires: Body Milestone | Landing, Mun | Offered once the Mun has been landed on |
| Requires: Facility Level | Astronaut Complex, level 2 | |
| Contract Settings | Deadline 120 days, Exceptional, rewards and penalties | |

1° on the Mun is about 3.5 km, so a 6° range spreads the spots over roughly 20 km.

### Stage 1: Jedmund appears, and the launch check

```
Start ──► Spawn Kerbal: Jedmund (stranded, landed)  [Use Variables: lat @/rescueLat, lon @/rescueLon]
      ──► All Of "Launch a rescue lander" (same vessel)
             ├─ New Vessel
             ├─ At Least 3 Seats                     (Vessel Crew Capacity)
             ├─ At Most 2 Crew (a Seat for Jedmund)  (Vessel Has Astronauts, at least 1, at most 2)
             ├─ A Scientist Aboard                   (Vessel Has Astronauts, Scientist)
             └─ A Drill                              (Vessel Has Parts, ModuleResourceHarvester)
      ──► Land on the Mun
```

- **Use Variables** on Spawn Kerbal moves Jedmund to the random spot when the contract is accepted.
- "At most 2" counts only crew, so it's checked at launch, before Jedmund boards.

### Stage 2: work on the Mun, in any order

```
All Of "Work on the Mun" (same vessel)
   ├─► Reach Jedmund (Go to, 300 m) [Use Variables: rescue lat/lon] [Objective Options: +25,000 funds]
   │       └─► Jedmund Aboard (3 Crew)
   ├─► Reach the Science Site (Go to) [Use Variables: sample lat/lon]
   │       └─► Take a Surface Sample [Objective Options: +10 science]
   └─► Drill 5 Units of Ore (Vessel Has Resource)
                     ──► all rejoin at ──► Return to Kerbin
```

- **Branches can be chains**: "Reach Jedmund → Jedmund Aboard" is a two-step branch. The group is done when every branch has reached its end.
- The two **Go to** nodes have placeholder spots (2° N, 25° E); **Use Variables** replaces them with the random ones, and the player sees waypoints.
- **Objective Options** give individual steps their own rewards and completion messages.

### Stage 3: home

```
Return to Kerbin ──► Recover Jedmund on Kerbin ──► Change Counter (munRescues +1) ──► Message Inbox "Thank you"
```

### The extras

- **Optional bonus:** *Plant a Flag on the Mun*, **unconnected** (any time, any vessel), with Objective Options → **Optional**, +15,000 funds.
- **Failure condition:** Start → *Jedmund Killed* (Kerbal Killed), marked as a **Fail** end node. If Jedmund dies at any point, the contract fails.

![In flight on the Mun, the contract's objective list with "Reach Jedmund" done and the waypoint for the science site visible on the surface.](images/walk-mun-rescue-ingame.png)

**Make it yours:** change the crash site, swap the drill for a Kerbalism greenhouse, add a Countdown for "Jedmund's oxygen runs out in 30 days", or add a Requires: Counter so a second rescue is only offered after `munRescues` is 1.

---

## All templates

| Template | What it shows |
|---|---|
| Biome Field Report | Biome variable |
| Buoyancy Test | Vessel Has Parts by category, Splashed Vessel |
| Coast Guard Rescue | A stranded Kerbal splashed down, a 1-day deadline |
| Crewed Mun Exploration | An inverted Body Milestone ("until a crew has returned") |
| Explore Kerbin | A simple chain: reach space (sub-orbital), orbit, return home |
| Explore the Mun | Chain, requirement, Objective Options |
| First Flight | Flying and Landed Vessel, Award Experience |
| First Tourist Orbit | Carry Passengers |
| Grand Tour | All Of, same vessel |
| Inner Planets Landing Tour | Landings in either order with one crewed vessel |
| Island Airfield Landing | Visit Location (known place) |
| KSC Aerial Survey | Visit Location (random spots near a place) |
| KSC Air Race | Waypoints near each other, None Of, No Staging, Flight Conditions, Any Of, Countdown, Mission Clock |
| KSC Flyover | Fly Through, Go to |
| Keostationary Orbit | Reach Orbit with Ap/Pe limits, Vessel Type |
| Kerbalism - Beyond the Heliopause | Radiation Zone (heliopause) |
| Kerbalism - Mun Expedition | Supplies, landed stay |
| Kerbalism - Orbital Greenhouse | Has Facility |
| Kerbalism - Orbital Laboratory | Has Facility, 2 crew |
| Kerbalism - Radiation Belt | Radiation Zone |
| Kerbalism - Thirty Days in Orbit | Supplies, Crewed Stay |
| Kerbin Beach Biome Study | Biome science, All Of with *Same vessel* off, per-step rewards |
| Kerbin CommSat Network | Contract Vessels, Orbit Slot, nested All Of |
| Kerbin Molniya Satellite | Reach Generated Orbit, All Of (new vessel, antenna, batteries) |
| Kerbin Moons Tour | Repeat for Each over an Other (list) variable, per-copy rewards, Requires: Expression |
| Kerbin Station Core | A Contract Vessel other contracts can use |
| Kerbin Station Resupply | An earlier contract's vessel, Test Distance |
| Minmus Ore Delivery | Vessel Has Resource, chains |
| Minmus Outpost | The same for a landed base |
| Minmus Prospecting Survey | Waypoints, At Least N, Countdown with a failure message, Mission Clock, Requirement Group |
| Moon Flyby | One contract each |
| Mun Flyby Tour | Carry Passengers (3 tourists), SOI Reached |
| Mun Orbital Station | An All Of build list: seats, docking port, orbit, vessel type |
| Mun Rescue Expedition | **Almost everything** |
| Mun Site Survey | Visit Location (random spot on a body) |
| Mun Surface Science | Collect Science |
| Orbital Salvage | Spawn Options, Docking, Contract Vessel by docking, Change Vessel Ownership, Destroy Target, Experimental Part |
| Part Test - Flea | Part Test |
| Plant a Flag on Minmus | Plant Flag |
| Recover a Lost Probe | Spawn Vessel, Vessel Recovery |
| RemoteTech - Duna Probe Uplink | Signal Delay |
| RemoteTech - Kerbin Relay Network | Network Coverage, Requires: RemoteTech Coverage |
| RemoteTech - Mun Relay Satellite | Has Antenna, KSC Connection, inverted Active Range |
| RemoteTech - Three-Satellite Network | The same with RemoteTech links |
| Rescue from Kerbin Orbit | Spawn Kerbal (stranded), Kerbal Recovery |
| SCANsat - Duna Survey | Several scans, Requirement Group (Any Of) |
| SCANsat - Eve High-Res Survey | High-resolution scans |
| SCANsat - Kerbin Altimetry Survey | Scan Coverage, Requires: SCANsat Coverage |
| Space Hotel | A big All Of build list |
| Uncharted Landing | Body variable, Use Variables |
| Weather Network Bonus | Requires: Counter |
| Weather Satellite | Change Counter |
