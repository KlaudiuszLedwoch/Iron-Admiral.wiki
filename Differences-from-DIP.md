# Differences from DIP

Iron Admiral is built on **DIP The Great Game 1.3.5** (with TweaksAndFixes). I keep DIP's content - hulls, parts, playable nations, the map and the technology tree - and change how battles, the AI and the campaign work. This page compares the two at feature level. The historical sources behind the changes are listed at the end of the page.

**Reference point:** the newest beta. Each table says which build it describes. "Stable since 1.2.N" means the feature is also in the stable line from that version on; "beta only" means it is so far only in the beta. Every Iron Admiral mechanic has its own switch in the F10 panel.

## What I keep from DIP

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Hulls and parts | Several hundred hulls and superstructures added for new nations and eras | Kept | stable since 1.2.0 |
| Playable nations | Eleven more nations playable (Portugal, the Netherlands, the Ottoman Empire / Byzantium and others) | Kept | stable since 1.2.0 |
| Technology tree | Reworked: technologies removed, added, re-dated | Kept; my research changes sit on top (see below) | stable since 1.2.0 |
| Refits | Same refit economy as the base game | Kept; a ship already above the current displacement limit can be refitted; treaty-era refit allowance | stable since 1.2.21 |
| Fire spread, torpedo-tube explosions, torpedo flooding | DIP values | Kept - closer to the record than the base game | stable since 1.2.69 |

_Reference: Iron Admiral 1.2.78-beta.262 (DIP_GG_Fixes 1.11.1162) / stable 1.2.77.5, 9 November 2026; compared with DIP 1.3.5._

## Ballistics, accuracy and damage

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Shell flight | Very flat arcs: in a measured test the shells flew with about a third of real gravity and fell at a shallow angle | Every arc rebuilt from physics: real gravity, air drag by shell shape, historical muzzle velocity and shell weight; times of flight and angles of fall checked against range tables | stable since 1.2.69 |
| Gun range | A number from the gun table | The distance the shell flies at the elevation of its mount generation, with the ship's own gun and shell technologies | stable since 1.2.69 |
| Hit rates | Far above real battles in measured tests | Set by the fire-control equipment of the shooting ship (rangefinder or radar), calibrated on historical battles; the calendar year is never used | stable since 1.2.69 |
| Dispersion | Narrowed almost to a point | The game's own dispersion, wider or tighter with the fire-control technology of the ship | stable since 1.2.69 |
| Guns and shells by generation | DIP gun table | Rate of fire, range, muzzle velocity and shell weight of every calibre and generation follow real guns of the period | stable since 1.2.69 |
| Armour penetration | A simpler replacement table | Penetration of every shot from its physics (shell weight, striking velocity, angle of fall, plate quality), checked against historical range tables | stable since 1.2.74 |
| Penetration on screen and in the AI's judgement | Game table and game estimate | The gun window (every game language) and the AI's "can I penetrate" use the same physics as the hit; the AI judges with its largest gun | beta only (since 1.2.75-beta.5) |
| Armour quality | Each plate multiplied again by its armour technology on top of the penetration table | Plate counted by its quality relative to Krupp cemented armour | stable since 1.2.70 |
| Angle of impact | Base game handling | Obliquity of the hit counts | stable since 1.2.48 |
| Shells passing through | Almost harmless | Real damage, by the part of the ship the shell went through (calibration still in progress) | stable since 1.2.73 |
| Full penetrations | DIP damage values | Historical damage model, from war damage reports | stable since 1.2.74 |
| HE against thin plating | Bursts on the surface | Blows through plating much thinner than its calibre and bursts inside | stable since 1.2.69 |
| Torpedo damage | Base raised to the WWII level on top of torpedo technologies | The game's base, scaled by the torpedo technologies of the firing ship | stable since 1.2.69 |
| Aiming at close range | Base game aiming | With a flat trajectory gunners aim AP at the waterline | stable since 1.2.74 |
| Hit log | - | Every hit logged with calibre, result, place struck and damage; battle summary | stable since 1.2.71; damage actually dealt: beta only (1.2.75-beta.2) |

_Reference: Iron Admiral 1.2.78-beta.262 (DIP_GG_Fixes 1.11.1162) / stable 1.2.77.5, 9 November 2026; compared with DIP 1.3.5._

## Ship weights and designs

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Machinery weight | Battleship and cruiser machinery close to each other | Battleship machinery heavier and cruiser machinery lighter per horsepower, as on real ships | stable since 1.2.69 |
| Fuel for range | Much heavier than the base game | Follows real ships of the period | stable since 1.2.69 |
| Secondary mounts | Light armour weight | Armour weight of secondary mounts as in the period; small guns allowed in casemates | stable since 1.2.69 |
| AI ship designer | Often fails on overweight designs and old hulls | Newest hulls only, finished designs kept and reused, calibre and turret limits by displacement, light guns trimmed before armour | stable since 1.2.69 |
| Historical classes | - | Real classes rebuilt from historical data, used first in custom battles and by the AI when they fit (180 classes of 14 navies in the beta since 1.2.75-beta.4; 147 classes of 11 navies in the stable line) | stable since 1.2.48 |
| Shippack designs | Not included | Included, with technologies unknown to DIP removed | stable since 1.2.47 |
| Custom battles | Pregenerated step tries designs made for removed technologies | Historical classes first, the broken pregenerated step off by default | stable since 1.2.52 |

_Reference: Iron Admiral 1.2.78-beta.262 (DIP_GG_Fixes 1.11.1162) / stable 1.2.77.5, 9 November 2026; compared with DIP 1.3.5._

## AI and orders in battle

| Area | DIP 1.3.5 | Iron Admiral | Status |
|---|---|---|---|
| Torpedo attacks | Base game behaviour | Light forces charge by torpedo range and speed, withdraw to reload and come back; massed attacks only with enough boats | stable since 1.2.0 |
| Fleet doctrine | Base game behaviour | Battle line first, destroyers once the lines are engaged, cruisers guard and pin; each navy and period has its own doctrine | stable since 1.2.54 |
| Retreat and pursuit | Base game behaviour | A division that cannot escape fights; hopeless battleships withdraw under cover of cheaper ships; AI battleships stay in action when they cannot pierce the enemy line | stable since 1.2.0, extended to 1.2.70 |
| Escort first | - | Convoy battles: escorts engaged before the transports | stable since 1.2.72 |
| Division orders | - | Screen, Scout, Torpedo, Free action, Hunt, on a folding panel (Alt+1-6); Finish off - go for badly damaged enemies (Alt+7) | stable since 1.2.69; Finish off beta only (since 1.2.75-beta.6) |
| Scouts | - | Head for smoke reported by the lookouts and close until the ship can be identified | stable since 1.2.72 |
| Torpedo settings and targets | - | Run setting and class priorities for torpedoes of the player's divisions | stable since 1.2.72 |
| Gun orders | - | Target priorities for main and secondary batteries of the player's divisions | stable since 1.2.73 |
| Crews | DIP crew values | Much wider gap; surrender and panic by training | stable since 1.2.0 |
| Prizes | Base game handling | Captured by the winner, with their design | stable since 1.2.24 |
| Dispatches | - | Short reports above the ships; crews' voices | stable since 1.2.54 (voices since 1.2.74); in each navy's own language: beta only (1.2.75-beta.3) |

_Reference: Iron Admiral 1.2.78-beta.262 (DIP_GG_Fixes 1.11.1162) / stable 1.2.77.5, 9 November 2026; compared with DIP 1.3.5._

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
| Great powers and nations | Scandinavia and Byzantium as great powers | Denmark (with Iceland, the Faroes, Greenland) replaces Scandinavia; Sweden is a minor with Norway until 1905; the Ottoman Empire in place of Byzantium; Panama Colombian until 1903 | beta only (1.2.77) |
| Starting fleets | Some great powers start without ships (as in DIP) | Every great power starts with a fleet; the starting crew pool follows the naval budget | beta only (1.2.77) |
| Oil | Fixed deposits (as in DIP) | Historical oil of Romania and Galicia from 1890; optional random distribution of deposits still to be discovered | beta only (1.2.77) |
| Armies | Size by population, hidden budget (as in DIP) | Capped by what the economy can pay; weaker far from home; army budget set by a slider in the Finances window; garrisons of occupied provinces paid from it, with their cost shown | beta only (1.2.77) |
| Shipyards | Dock grows by research only (as in DIP) | Industrial fund: a share of revenue goes to the industry and the largest dock grows when it covers the next step | beta only (1.2.77) |
| Build times | Short for large ships (as in DIP) | At least the historical yard times (light cruisers about two years, heavy ships 30-36 months), a quarter less in wartime; ships laid down only in a port large enough to hold them | beta only (1.2.77) |
| Ports on the map | - | Selecting a task force rings your ports green where it fits and red where it does not | beta only (1.2.77) |
| Relations | No explanation (as in DIP) | Monthly report lists the net change of relations with each nation and its largest causes | beta only (1.2.77) |
| Wars | No limit (as in DIP) | An AI nation already fighting two wars declares no new war itself | beta only (1.2.77) |
| Admiral command limit | - | 12 ships until 1909, 16 from 1910, 24 from 1930; ships beyond it shoot worse and obey orders late (better crews halve both) | beta only (1.2.77) |
| Control zone | 20-100 km by tonnage (as in DIP) | Grows with the speed of the slowest ship and the shortest range in the force, up to 300 km | beta only (1.2.77) |

_Reference: Iron Admiral 1.2.78-beta.262 (DIP_GG_Fixes 1.11.1162) / stable 1.2.77.5, 9 November 2026; compared with DIP 1.3.5._

## Sources

The DIP side comes from a file-by-file comparison of DIP 1.3.5 with the base game data and from test battles with DIP values. The Iron Admiral side comes from the [changelog](Changelog-EN) and the [in-game help](In-game-help), where every changed combat value has its historical source.
