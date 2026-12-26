# Differences from DIP

Iron Admiral is built on **DIP The Great Game 1.3.5** (with TweaksAndFixes). I keep DIP's content - hulls, parts, playable nations, the map and the technology tree - and change how battles, the AI and the campaign work. This page compares the two at feature level. The historical sources behind the changes are listed at the end of the page. DIP is used under the Apache 2.0 licence its author published on GitHub, with his permission; details are in the mod's licence folder and in the in-game Help, chapter Credits and licences.

**Reference point:** the newest beta. Each table says which build it describes. "Stable since 1.2.N" means the feature is also in the stable line from that version on; "beta only" means it is so far only in the beta. Every Iron Admiral mechanic has its own switch in the F10 panel.

## What I keep from DIP

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Hulls and parts | Several hundred hulls and superstructures added for new nations and eras | Kept | stable since 1.2.0 |
| Playable nations | Eleven more nations playable (Portugal, the Netherlands, the Ottoman Empire / Byzantium and others) | Kept; 8 more playable nations taken from DIP Extended | stable since 1.2.0; DIP Extended nations since 1.2.78 |
| Technology tree | Reworked: technologies removed, added, re-dated | Kept; my research changes sit on top (see below) | stable since 1.2.0 |
| Refits | Same refit economy as the base game | Kept; a ship already above the current displacement limit can be refitted; treaty-era refit allowance | stable since 1.2.21 |
| Fire spread, torpedo-tube explosions, torpedo flooding | DIP values | Kept - closer to the record than the base game | stable since 1.2.69 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Ballistics, accuracy and damage

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Shell flight | Very flat arcs: in a measured test the shells flew with about a third of real gravity and fell at a shallow angle | Every arc rebuilt from physics: real gravity, air drag by shell shape, historical muzzle velocity and shell weight; times of flight and angles of fall checked against range tables | stable since 1.2.69 |
| Gun range | A number from the gun table | The distance the shell flies at the elevation of its mount generation, with the ship's own gun and shell technologies | stable since 1.2.69 |
| Hit rates | Far above real battles in measured tests | Set by the fire-control equipment of the shooting ship (rangefinder or radar), calibrated on historical battles; the calendar year is never used | stable since 1.2.69 |
| Dispersion | Narrowed almost to a point | The game's own dispersion, wider or tighter with the fire-control technology of the ship | stable since 1.2.69 |
| Guns and shells by generation | DIP gun table | Rate of fire, range, muzzle velocity and shell weight of every calibre and generation follow real guns of the period | stable since 1.2.69 |
| Armour penetration | A simpler replacement table | Penetration of every shot from its physics (shell weight, striking velocity, angle of fall, plate quality), checked against historical range tables | stable since 1.2.74 |
| Penetration on screen and in the AI's judgement | Game table and game estimate | The gun window (every game language) and the AI's "can I penetrate" use the same physics as the hit; the AI judges with its largest gun | stable since 1.2.74.1 |
| Armour quality | Each plate multiplied again by its armour technology on top of the penetration table | Plate counted by its quality relative to Krupp cemented armour | stable since 1.2.70 |
| Angle of impact | Base game handling | Obliquity of the hit counts | stable since 1.2.48 |
| Shells passing through | Almost harmless | Real damage, by the part of the ship the shell went through (calibration still in progress) | stable since 1.2.73 |
| Full penetrations | DIP damage values | Historical damage model, from war damage reports | stable since 1.2.74 |
| HE against thin plating | Bursts on the surface | Blows through plating much thinner than its calibre and bursts inside | stable since 1.2.69 |
| Torpedo damage | Base raised to the WWII level on top of torpedo technologies | The game's base, scaled by the torpedo technologies of the firing ship | stable since 1.2.69 |
| Aiming at close range | Base game aiming | With a flat trajectory gunners aim AP at the waterline | stable since 1.2.74 |
| Hit log | - | Every hit logged with calibre, result, place struck and damage; battle summary | stable since 1.2.71; damage actually dealt since 1.2.75 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Ship weights and designs

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Machinery weight | Battleship and cruiser machinery close to each other | Battleship machinery heavier and cruiser machinery lighter per horsepower, as on real ships | stable since 1.2.69 |
| Fuel for range | Much heavier than the base game | Follows real ships of the period | stable since 1.2.69 |
| Secondary mounts | Light armour weight | Armour weight of secondary mounts as in the period; small guns allowed in casemates | stable since 1.2.69 |
| AI ship designer | Often fails on overweight designs and old hulls | Newest hulls only, finished designs kept and reused, calibre and turret limits by displacement, light guns trimmed before armour | stable since 1.2.69 |
| Historical classes | - | Real classes rebuilt from historical data, used first in custom battles and by the AI when they fit (180 classes of 14 navies since 1.2.75, 94 more classes since 1.2.77) | stable since 1.2.48 |
| Shippack designs | Not included | Included, with technologies unknown to DIP removed | stable since 1.2.47 |
| Custom battles | Pregenerated step tries designs made for removed technologies | Historical classes first, the broken pregenerated step off by default | stable since 1.2.52 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## AI and orders in battle

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Torpedo attacks | Base game behaviour | Light forces charge by torpedo range and speed, withdraw to reload and come back; massed attacks only with enough boats | stable since 1.2.0 |
| Fleet doctrine | Base game behaviour | Battle line first, destroyers once the lines are engaged, cruisers guard and pin; each navy and period has its own doctrine | stable since 1.2.54 |
| Retreat and pursuit | Base game behaviour | A division that cannot escape fights; hopeless battleships withdraw under cover of cheaper ships; AI battleships stay in action when they cannot pierce the enemy line | stable since 1.2.0, extended to 1.2.70 |
| Escort first | - | Convoy battles: escorts engaged before the transports | stable since 1.2.72 |
| Division orders | - | Screen, Scout, Torpedo, Free action, Hunt, on a folding panel (Alt+1-6); Finish off - go for badly damaged enemies (Alt+7) | stable since 1.2.69; Finish off since 1.2.75 |
| Scouts | - | Head for smoke reported by the lookouts and close until the ship can be identified | stable since 1.2.72 |
| Torpedo settings and targets | - | Run setting and class priorities for torpedoes of the player's divisions | stable since 1.2.72 |
| Gun orders | - | Target priorities for main and secondary batteries of the player's divisions | stable since 1.2.73 |
| Crews | DIP crew values | Much wider gap; surrender and panic by training | stable since 1.2.0 |
| Prizes | Base game handling | Captured by the winner, with their design | stable since 1.2.24 |
| Dispatches | - | Short reports above the ships; crews' voices | stable since 1.2.54 (voices since 1.2.74); in each navy's own language since 1.2.75 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Campaign, economy and politics

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Fog of war | Base game visibility | Strategic map, contact reports and identification in battle depend on reconnaissance; the AI is in the same fog | stable since 1.2.31 |
| Economy | DIP economy values | DIP values underneath, plus inflation, credit rating, loans and savings, treasury panel (F8) | stable since 1.2.16 |
| Series production | - | Prototype, learning curve, batches, shipyard workload | stable since 1.2.16 |
| Treasury crisis | - | War loan, money printing or fleet cuts | stable since 1.2.0 |
| Diplomacy | DIP values | Relations worsen faster than they improve; coalitions against a dominant power | stable since 1.2.20 |
| Minor nations | DIP map | Historical territories restored, stronger minors, fleets pass to the conqueror | stable since 1.2.0 |
| Occupied lands | - | Decisions province by province for player and AI; risings in occupied core provinces | stable since 1.2.69 (risings since 1.2.30) |
| Lost territory | - | Great powers work to win back lost provinces | stable since 1.2.69 |
| Research | DIP research | National research profiles; technology diffusion and catch-up | stable since 1.2.0 (diffusion since 1.2.69) |
| Ship trade | - | Buying and selling ships (F9), refits for buyers | stable since 1.2.48 (refits since 1.2.69) |
| Settings | - | Every mechanic switchable in the F10 panel; problem report button | stable since 1.2.22 |
| Great powers and nations | Scandinavia and Byzantium as great powers | Denmark (with Iceland, the Faroes, Greenland) replaces Scandinavia; Sweden is a minor with Norway until 1905; the Ottoman Empire in place of Byzantium; Panama Colombian until 1903 | stable since 1.2.77 |
| Starting fleets | Some great powers start without ships (as in DIP) | Every great power starts with a fleet; the starting crew pool follows the naval budget | stable since 1.2.77 |
| Oil | Fixed deposits (as in DIP) | Historical oil of Romania and Galicia from 1890; optional random distribution of deposits still to be discovered | stable since 1.2.77 |
| Armies | Size by population, hidden budget (as in DIP) | Capped by what the economy can pay; weaker far from home; army budget set by a slider in the Finances window; garrisons of occupied provinces paid from it, with their cost shown | stable since 1.2.77 |
| Shipyards | Dock grows by research only (as in DIP) | Industrial fund: a share of revenue goes to the industry and the largest dock grows when it covers the next step | stable since 1.2.77 |
| Build times | Short for large ships (as in DIP) | At least the historical yard times (light cruisers about two years, heavy ships 30-36 months), a quarter less in wartime; ships laid down only in a port large enough to hold them | stable since 1.2.77 |
| Ports on the map | - | Selecting a task force rings your ports green where it fits and red where it does not | stable since 1.2.77 |
| Relations | No explanation (as in DIP) | Monthly report lists the net change of relations with each nation and its largest causes | stable since 1.2.77 |
| Wars | No limit (as in DIP) | An AI nation already fighting two wars declares no new war itself | stable since 1.2.77 |
| Admiral command limit | - | 12 ships until 1909, 16 from 1910, 24 from 1930; ships beyond it shoot worse and obey orders late (better crews halve both) | stable since 1.2.77 |
| Control zone | 20-100 km by tonnage (as in DIP) | Grows with the speed of the slowest ship and the shortest range in the force, up to 300 km | stable since 1.2.77 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Naval aviation

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Carriers in battle | Carrier hulls without working air operations | Carriers launch, form up and land their air groups; torpedo bombers, dive bombers and fighters with historical air group sizes per navy and year | stable since 1.2.78 |
| Air combat | - | Fighters escort their wave, intercept attackers and run out of ammunition; flak by calibre, with the proximity fuze from its technology | stable since 1.2.78 |
| Bombs and aerial torpedoes | - | Historical bombs and torpedoes; hits damage hull and crew; hangar fires on carriers; torpedo runs can fail by torpedo technology | stable since 1.2.78 |
| Aircraft models | - | National types by year at true size and in national paint; carrier models of the main classes | stable since 1.2.78 |
| Carrier design | Not available | Own carrier designs with island, air group shown in the designer; ready historical carrier designs | stable since 1.2.78; hulls with models of their own for all carriers: beta only (since 1.2.79-beta.7) |
| Carrier strikes | - | Strikes follow each new sighting of the enemy; every carrier launches; sinkings and hits are credited to the carrier | stable since 1.2.78 |
| Cost of carriers | Base game cost | 3 times the build cost, 5 times the upkeep | stable since 1.2.78 |
| Carriers on the map | - | Carrier strikes on enemy forces and ports within the air group's radius | stable since 1.2.78 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Submarines and mines

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Submarines | Abstract campaign submarines only | A ship class of their own (SS) with six hulls and ready designs; historical submarine and anti-submarine data; attacks of enemy submarines on your ships and of your own submarines can be fought as battles; ships with a hydrophone or sonar search, ships with depth charges attack, in custom battles each side has a submarine | the ship class, its hulls and the campaign battles: beta only, on by default since 1.2.79-beta.7 (your own submarines since 1.2.79-beta.8); stable since 1.2.78: a submarine for each side in custom battles from 1900 on, submarines in the campaign as an experiment, off by default |
| Mines | - | Minefields in the campaign, mine technologies (added to older saves), minelayers | stable since 1.2.78 |

_Reference: submarines Iron Admiral 1.2.79-beta.16 (DIP_GG_Fixes 1.11.2324), 25 December 2026; mines Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308), 24 December 2026._

## Armour and survivability

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Layered armour | Several plates added together with a multiplier | Each plate resists on its own; a thin outer plate strips the cap of an AP shell; the fuze can burst the shell between plates | stable since 1.2.78 |
| Citadel | - | The citadel follows the length of the belt; the designer warns when the vitals are not covered | stable since 1.2.78 |
| Upper works | One value for all ships | Upper works armour by ship type; HE against turrets judged by the plate | stable since 1.2.78 |
| Capsizing | Base game | Battleships capsize more readily after heavy flooding | stable since 1.2.78 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Battle presentation and weather

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Orders | Base game panel | Orders as icons above the bottom bar, with division and squadron cards | stable since 1.2.78 |
| Weather | Base game weather | Weather by the latitude and season of the battle, from an atlas; storms, haze and sun breaks | stable since 1.2.78 |
| Sea | Base game sea | Ships ride the waves when ship rocking is switched on (off by default); spray and green water on the sides and upper works, by the force of the impact | stable since 1.2.78 |
| Ships | Base game look | Weathered steel, rust that grows with time at sea since the last port call, navy-specific paint; funnel smoke by engine, power, speed and wind | stable since 1.2.78 |
| Screenshots | - | Close-up and aircraft-view screenshots from the F10 panel | stable since 1.2.78 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Campaign additions in 1.2.78

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Peace treaties | Wars often went on after peace | Peace treaties hold for 5 years; breaking one costs the breaker | stable since 1.2.78 |
| Diplomacy | DIP values | Alliances that last, a balance of power (nations take the weaker side), memory kept in the save; allies help a land offensive only when they are at war with the defender | stable since 1.2.78 |
| Naval treaties | - | Battleship limits and treaties, also for ships ordered abroad | stable since 1.2.78 |
| Ships built abroad | - | Foreign orders follow the buyer's treaty limits and are marked in the builder's fleet | stable since 1.2.78 |
| AI designs | Generated every turn | AI picks from a library of historical and community designs on its own hulls and research | stable since 1.2.78 |
| Task forces | Base game orders | Return to port, fleet operations, names; AI forces gather before they attack | stable since 1.2.78 |
| Bailouts | Base game | Every further bailout costs more naval prestige | stable since 1.2.78 |

_Reference: Iron Admiral 1.2.78.2 (DIP_GG_Fixes 1.11.2308) / stable 1.2.78.2, 24 December 2026._

## Sources

The DIP side comes from a file-by-file comparison of DIP 1.3.5 with the base game data and from test battles with DIP values. The Iron Admiral side comes from the [changelog](Changelog-EN) and the [in-game help](In-game-help), where every changed combat value has its historical source.
