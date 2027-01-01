# DCS Douglas DC-8 Family
## Introduction
This mod adds a family of AI-flown Douglas DC-8s to DCS World: a freighter, two tankers, an AWACS, a maritime patrol aircraft, an electronic warfare aircraft and a signals intelligence aircraft. Each one comes with its original JT3D engines or with the later CFM56.

The DC-8 was Douglas's first jet airliner. It first flew in 1958, and 556 were built. The aircraft here are based on the DC-8F-55 Jet Trader, a freighter version with turbofan engines.

You place these aircraft in the Mission Editor like a KC-135. **They are AI only and can't be flown by players.**

**Current version: 0.19.0**

<img width="800" alt="DC-8-55 in the Canyon Western Airlines livery on approach" src="images/dc-8-55.jpg" />

## AI Usage Disclosure
This mod was made with generative AI. I used Claude, an AI model made by Anthropic, for all versions.

**Done by me (SirPueo):**
- The direction of the mod, including which aircraft, features and liveries to add and what to correct
- Testing in DCS World. Claude cannot run DCS, so it only checked files and rendered previews outside the game.
- Supplying reference material, the Royal Hawaiian Navy roundel, and the F-14 and E-2 liveries that the Hawaiian schemes are based on

**Made with Claude, at my direction:**
- **3D models:** all aircraft, engines, damage, wrecks and parked versions
- **Textures and liveries:** all of the paint, including the invented airlines
- **Engine sounds:** generated for this mod, not recorded
- **Unit files:** the flight, engine, damage, tanker, radar and weapon settings
- **Test missions**
- **Documentation:** the PDF overview and this readme

Claude worked from Boeing's DC-8 airport planning manual, a United Airlines DC-8 flight manual, NASA and FAA papers, and photos. Where nothing was available it filled in the gaps, so treat small details and the military equipment as representative designs and not as accurate copies. `Data/dc8_55_data.lua` marks which numbers have a source and which are guesses.

## Features
- Seven aircraft with two engine choices each, which makes 14 flying types
- 16 parked versions with engine covers or an open cargo door
- 82 liveries, of which 13 come with the mod and 69 are in optional packs
- Boom and hose refueling, a working AWACS radar, and an armed patrol aircraft with a weapon bay
- Moving gear, flaps, control surfaces and spoilers, turning fans, and thrust reversers that open on landing
- Navigation, landing and taxi lights, flashing beacons, engine smoke and a visible flight crew
- Bullet holes, parts that break off, and a wreck for each aircraft
- 39 test missions on the free Caucasus map

## Install
1. Download the mod from the [Releases page](https://github.com/SirPueo/DCS-DC-8-Mod/releases). Both mod files are needed.

| File | Holds | Size |
| --- | --- | --- |
| `DC-8-55_AI_v0.19.0_mod_1of2.zip` | **Needed:** models and missions | 322 MB |
| `DC-8-55_AI_v0.19.0_mod_2of2.zip` | **Needed:** textures, sounds and standard liveries | 327 MB |
| `DC-8-55_AI_v0.19.0_liveries_airlines.zip` | Optional: 14 airlines | 227 MB |
| `DC-8-55_AI_v0.19.0_liveries_P-24A.zip` | Optional: 20 liveries for the P-24A | 181 MB |
| `DC-8-55_AI_v0.19.0_liveries_other_aircraft.zip` | Optional: 35 military liveries | 193 MB |

2. Close DCS. If you have an older version, move out any liveries you added yourself, then delete its `DC-8-55` folder from `Mods\aircraft`. Do not copy over it, and use the livery packs of the same version: older packs do not work on the parked versions.
3. Extract the files into **C:\Users\Username\Saved Games\DCS**, in any order. The `Mods`, `Missions` and `Liveries` folders merge with the ones already there.
4. Check that this file exists: **C:\Users\Username\Saved Games\DCS\Mods\aircraft\DC-8-55\entry.lua**
5. Start DCS.

The mod takes about 2.7 GB on disk, or 7.9 GB with all livery packs.

## Aircraft Overview
Only the DC-8F-55 and the EC-24A are based on aircraft that existed.

| Aircraft | Name in the Mission Editor | Tasks | Background |
| --- | --- | --- | --- |
| DC-8-55 | DC-8F-55 Jet Trader | Transport | Real |
| KC-24A | KC-24A Tanker (boom) | Refueling | Fictional |
| KC-24B | KC-24B Tanker (hoses) | Refueling | Fictional |
| DC-8 AWACS | DC-8 AWACS | AWACS | Proposed, never built |
| P-24A | P-24A Maritime Patrol | Antiship Strike, CAS, Ground Attack, Pinpoint Strike, Reconnaissance | Fictional |
| EC-24A | EC-24A Electronic Warfare | Reconnaissance, Transport | Real, one aircraft |
| RC-24A | RC-24A Signals Intelligence | Reconnaissance, Transport | Fictional |

The versions with CFM56 engines have CFM56 at the end of the name.

<details>
<summary>Countries for each aircraft</summary>

All seven are available to the USA, Germany, CJTF Blue and CJTF Red.

| Aircraft | Also available to |
| --- | --- |
| DC-8-55 | France, Canada, Italy, Spain |
| KC-24A, KC-24B | USAF Aggressors, UK, France, Canada, Italy, Spain, Turkey, Israel, Australia, Brazil |
| DC-8 AWACS | USAF Aggressors, UK, France, Canada, Italy, Spain, Turkey, Israel, Japan |
| P-24A | USAF Aggressors, UK, Canada, Italy, Spain, Australia, Norway, the Netherlands, Japan, South Korea, New Zealand, Portugal, Greece, Brazil, Pakistan, Iran, Argentina, Chile, Thailand |
| EC-24A, RC-24A | USAF Aggressors, UK, France |

</details>

### DC-8F-55 Jet Trader
The freighter that the whole family is built on, with a main cargo door at the front left. It also flies as an airliner in the airline liveries.

**Performance Specs:**
- Length: 150.7 ft (45.9 m)
- Wingspan: 142.4 ft (43.4 m)
- Empty weight: 131,230 lb (59,525 kg)
- Maximum takeoff weight: 325,000 lb (147,418 kg)
- Maximum landing weight: 240,000 lb (108,862 kg)

<img width="800" alt="DC-8-55 lifting off" src="images/dc-8-55-takeoff.jpg" />

### KC-24A and KC-24B Tankers
The DC-8 tanker as if it had won against the KC-135. No such aircraft existed.

- **KC-24A:** has a flying boom, for receivers such as the F-16, F-15E and A-10. Lamps under the belly guide the receiver into position, as on the KC-135.
- **KC-24B:** has two hose pods, for probe receivers such as the F/A-18, F-14 and AV-8B. Three director lights under the tail of each pod guide the receiver: green when it is in the refueling range, amber when the hose is out and ready, red when it is too close or the hose is moving.
- **Full fuel:** 194,000 lb with JT3D engines, or about 192,000 lb with CFM56

<img width="800" alt="KC-24A refueling a C-141 with its boom" src="images/kc-24a-refueling.jpg" />

<img width="800" alt="KC-24A with a C-141 on the boom" src="images/kc-24a-c-141.jpg" />

<img width="800" alt="On the hose of a Kingdom of Hawaii KC-24B, seen from the F-14 cockpit, with the green director light on" src="images/kc-24b-refueling.jpg" />

*On the hose of the KC-24B in an F-14. The green director light on the pod shows that the receiver is in the refueling range.*

| | |
| --- | --- |
| <img width="400" alt="Instant photo of the KC-24B's basket on the probe, from the F-14 cockpit" src="images/kc-24b-from-f-14-1.jpg" /> | <img width="400" alt="Instant photo of the KC-24B's hose and wing, from the F-14 cockpit" src="images/kc-24b-from-f-14-2.jpg" /> |

**Mod Simplifications:**
- The boom does not follow the receiver sideways, and the right hose does not follow the probe.
- AI receivers only used the left hose in testing, so a second aircraft waits its turn. DCS's own KC-130 did the same.

### DC-8 AWACS
Douglas proposed a radar aircraft based on the DC-8 in the 1960s, but it was never built. This one has a 35 ft dome that turns six times a minute.

- Uses the radar and datalink settings of DCS's E-3A
- Shows as an E-3 on the radar warning receivers of the F-15C, F-15E, F-16, F/A-18, F-5E, A-10, AV-8B, JF-17 and Mirage F1, and as "E" on the C-130J. The F-14 shows it as "AI" and the F-4E as unknown.
- Takes fuel from a boom, such as those of the KC-24A and KC-135
- Carries 120 chaff and 60 flares

<img width="800" alt="DC-8 AWACS in Royal Air Force colors on the runway" src="images/dc-8-awacs.jpg" />

<img width="800" alt="DC-8 AWACS at altitude" src="images/dc-8-awacs-flight.jpg" />

### P-24A Maritime Patrol
A fictional, faster counterpart to the P-3 for the Cold War, and the only armed aircraft in the mod. It carries 120 chaff and 60 flares.

<img width="800" alt="Armed P-24A over a fjord" src="images/p-24a.jpg" />

<img width="800" alt="P-24A from behind, with weapons on all eight wing stations" src="images/p-24a-rear.jpg" />

| Stations | Weapons |
| --- | --- |
| 1 to 4 and 13 to 16 (wings) | AGM-84A and AGM-84D Harpoon, AGM-84E SLAM, AGM-65D and AGM-65F Maverick, Mark 46 torpedo, Mk-82, Mk-84, Rockeye, Zuni rockets |
| 5 to 12 (weapon bay) | Mark 46 torpedo, Mk-82, Rockeye |

- **Trucks and tanks:** give the group the task CAS and the order Attack Group.
- **A place on the ground:** use the task Ground Attack with the order Bombing or Attack Map Object.
- **Harpoon reach measured in DCS:** 67 nmi for the AGM-84A and 83 nmi for the AGM-84D.

**Mod Simplifications:**
- The sonobuoy tubes, magnetic detector, tail radar and infrared turret are for looks only. DCS has no sonobuoys or submarine hunting.

### EC-24A Electronic Warfare
The US Navy flew a single EC-24A, BuNo 163050, converted from a DC-8-54 freighter. It played the enemy's electronic warfare aircraft in training exercises and was retired in 1998.

<img width="800" alt="EC-24A in flight in DCS" src="images/ec-24a.jpg" />

| Real aircraft | In DCS |
| --- | --- |
| <img width="400" alt="The real EC-24A in storage at Davis-Monthan AFB" src="https://upload.wikimedia.org/wikipedia/commons/e/ef/EC24ABuNo163050.JPG" /> | <img width="400" alt="EC-24A on the runway in DCS" src="images/ec-24a-ground.jpg" /> |

*The real EC-24A in storage after its retirement. Photo: [YSSYguy, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:EC24ABuNo163050.JPG), CC BY-SA 3.0*

**Mod Simplifications:**
- It has no jammer and flies like a transport.

### RC-24A Signals Intelligence
A fictional listening aircraft with a long nose and antennas in the style of the RC-135V Rivet Joint. It takes fuel from a boom.

<img width="800" alt="RC-24A with CFM56 engines" src="images/rc-24a.jpg" />

<img width="800" alt="RC-24A from the left" src="images/rc-24a-left.jpg" />

**Mod Simplifications:**
- The antennas are for looks only. It does not detect, report or jam anything.

### JT3D and CFM56 Engines
| JT3D | CFM56 |
| --- | --- |
| <img width="400" alt="JT3D engines" src="images/engine-jt3d.jpg" /> | <img width="400" alt="CFM56 engines" src="images/engine-cfm56.jpg" /> |

| | JT3D-3B | CFM56-2-C1 |
| --- | --- | --- |
| Takeoff thrust, each engine | 18,000 lb | 22,000 lb |
| Cruise fuel use, per lb of thrust per hour | 0.78 lb | 0.671 lb |
| Extra empty weight | None | 7,194 lb |
| Climb from 5,000 to 35,000 ft* | 15.9 min | 11.3 min |
| Fuel used in the first 30 minutes* | 7,931 lb | 6,761 lb |

*\*Measured in DCS with the DC-8-55 at 240,000 lb.*

The CFM56 gave the real DC-8 Super 70 series its power. Those were converted from the longer DC-8-61, -62 and -63, so a DC-8-55 with these engines is fictional.

<img width="800" alt="NASA's DC-8-72 with CFM56 engines" src="https://upload.wikimedia.org/wikipedia/commons/c/c6/Douglas_DC-8.jpg" />

*A real DC-8 with CFM56 engines: NASA's DC-8-72 Airborne Laboratory. Photo: [NASA/Jim Ross](https://commons.wikimedia.org/wiki/File:Douglas_DC-8.jpg), public domain*

### Parked Versions
<img width="800" alt="Two parked DC-8-55s with red engine covers, in the Lotus Orient Airways and Hokuto Air Lines liveries" src="images/parked-engine-covers.jpg" />

<img width="800" alt="Parked DC-8-55 in the Ironwood Air Freight livery with its cargo door open" src="images/parked-cargo-door.jpg" />

- **Engine covers:** all 14 types, with red covers and "Remove before flight" streamers
- **Cargo door open:** the DC-8-55 with either engine

Place these as static objects in the category Planes. They have the same liveries as the flying versions. A livery made by someone else needs a small text file before it shows on them; the readme inside the mod explains how.

They also show up in the normal airplane list, but do not use them there. They would fly with the covers on or the cargo door open.

### Damage
Hits leave bullet holes and torn metal. The outer wings, engines, stabilizers, fin and AWACS dome can break off.

## Liveries
| Canyon Western Airlines | Ironwood Air Freight |
| --- | --- |
| <img width="400" alt="DC-8-55 in the Canyon Western Airlines livery" src="images/livery-canyon-western.jpg" /> | <img width="400" alt="DC-8-55 in the Ironwood Air Freight livery" src="images/livery-ironwood.jpg" /> |

| Aircraft | With the mod | In the optional packs |
| --- | --- | --- |
| DC-8-55 | Jet Trader | 14 airlines, Kingdom of Hawaii (grey, Ferris) |
| KC-24A, KC-24B | US Air Force, Generic grey | US Air Force (1980s white and blue, 1980s charcoal, 1990s grey McGuire), Royal Air Force, Canada, Australia, Brazil, France, Kingdom of Hawaii (grey, Ferris) |
| DC-8 AWACS | US Air Force bare metal, Generic grey | US Air Force 1980s grey, NATO, Royal Air Force, France, Japan, Kingdom of Hawaii (grey, Ferris) |
| P-24A | US Navy, Generic grey | Argentina, Australia, Brazil, Canada, Chile, Germany, Greece, Iran, Japan, the Netherlands, New Zealand, Norway, Pakistan, Portugal, South Korea, Spain, Taiwan, Thailand, Kingdom of Hawaii (grey, Ferris) |
| EC-24A | US Navy, Generic grey | US Navy 1990s low visibility, French Sarigue, Royal Air Force, Germany, Kingdom of Hawaii (grey, Ferris) |
| RC-24A | US Air Force, Generic grey | None |

- Every livery works with both engines and on the parked versions.
- The Kingdom of Hawaii is fictional, and most aircraft numbers are invented.
- The airlines are invented too: Pennine Jetways, Ausonia Linee Aeree, Lotus Orient Airways, Hokuto Air Lines, Air Baobab, Rift Valley International, Canyon Western Airlines, Aerovías Altiplano, Ironwood Air Freight, Nordkapp Cargo, Vedavia, Enkyo Air Lines, Glorian Airways and Great Rapid Airways. The last four are inspired by countries in the game *Papers, Please*.
- DCS has no Taiwan, so place that P-24A under CJTF Blue. The Hawaiian aircraft work under the USA or CJTF Blue.

## Mission Planning
- Use at least 8,000 ft of runway, or 10,000 ft with full fuel.
- With JT3D engines at full weight, order no more than about 29,000 ft.
- Stay under 240,000 lb for landing. Heavier aircraft land faster and need more runway.

## Test Missions
The missions are in **C:\Users\Username\Saved Games\DCS\Missions**. Start one and press F2 to watch.

| Missions | What they show |
| --- | --- |
| DC-8 test 1 to 8 | Level flight, landing, circuit, climb, full fuel takeoff, landings by weight, damage, attack by fighters |
| KC-24 test 1 to 5 | Boom refueling, hose refueling, a circuit with each tanker, damage |
| DC-8 AWACS test 1 to 5 | Boom refueling, radar beside an E-3A, circuit, damage, radar warning receiver (in test 5 you fly one of six aircraft, and need its module) |
| P-24A test 1 to 5 | Harpoons, torpedoes, Mavericks and bombs, circuit, damage |
| EC-24A test 1 to 3 | Level flight, circuit, damage |
| RC-24A test 1 to 3 | Boom refueling, circuit, damage |
| CFM56 test 1 to 5 | Circuit, climb against the JT3D, all seven aircraft together, refueling, damage |
| Lights test 1 and 2 | Night takeoff and landings, night refueling |
| Static test 1 and 2 | All parked versions, damage |
| Countermeasures test 1 | Missiles fired at the P-24A and the DC-8 AWACS |

## DCS-isms
- AI flies every approach about 2 degrees nose down. DCS's KC-135 does the same.
- AI may open the spoilers in flight, which the real DC-8 did not do. The two inboard thrust reversers open with them.
- Large aircraft can roll past their parking spot at some airfields. The KC-135 does the same.
- DCS 2.9.32 (November 2026) made Harpoons fly off in the wrong direction, from other aircraft too. [Eagle Dynamics' bug report](https://forum.dcs.world/topic/394232-harpoon-broken-guidance/) has since been marked solved, but this mod has not been checked against a fix.
- Torpedoes pass through some ships without exploding. The readme inside the mod lists the affected ships.

## Missing Features
- Flyable version with a cockpit. An early one was started and set aside.
- Jamming for the EC-24A and signals detection for the RC-24A
- Sonobuoys and submarine hunting for the P-24A
- Moving cargo door on the flying aircraft

## References and Credits
- Boeing, *DC-8 Airplane Characteristics for Airport Planning*
- United Airlines DC-8 Flight Manual
- NASA CR-96008 and other NASA and FAA papers
- [EC-24A BuNo 163050 at AirHistory.net](https://www.airhistory.net/aircraft/6387)
- [Douglas DC-8 on Wikipedia](https://en.wikipedia.org/wiki/Douglas_DC-8)
- [DCS-EFM-Project](https://github.com/brucebravehart/DCS-EFM-Project) (MIT License), used for Lua patterns and the test mission format
- [MakeHuman](http://www.makehumancommunity.org/) base body (CC0), used for the flight crew
- Kangaroo in the Australian roundel by Delapouite, [game-icons.net](https://game-icons.net/), CC BY 3.0, recolored

`LICENSES.txt` in the mod has the full list. The models were exported with Eagle Dynamics' Blender exporter, whose license allows non-commercial use only.
