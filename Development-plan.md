# Development plan

_As of 24 October 2026. The order changes when player reports show something more urgent; bug fixes always go first and reach both lines._

## The rule behind the historical overhaul

Wherever a historical source exists, the historical value is used first — without softening it for balance. If the game becomes harder or strange somewhere as a result, the rest of the game is recalibrated around history, not the other way round. Every change gets its own switch in the F10 panel. Everything works by the **technology fitted to each ship**, never by the calendar year; where a historical table is indexed by year, the historical year of the technology from the game data is the anchor. Radar and the gun generation (Mk) are accounted for in every aspect they influenced in reality.

## In the beta now (1.2.69 line)

- Physical ballistics: real time of flight and angle of fall for every calibre, muzzle velocity and shell shape (shell shape by technology); extreme-range shots fly a long, plunging arc.
- Hit rates calibrated against real battles by fire-control technology and radar; dispersion by technology, per gun.
- Historical rate of fire and range of naval guns by calibre and gun generation (Mk 1–5).
- Damage model: over-penetrations and shells breaking up on armour still damage the structure; torpedo warheads grow with torpedo technology.
- Historical weights: fuel, machinery by ship type, armour of secondary mounts; small guns in casemates.
- Occupied lands: holding another nation's core provinces costs money, unrest and relations; one decision per province each month (pay, autonomy, hard hand); AI follows the same rules.
- Division orders in battle: Screen, Scout, Torpedo attack, Free action — the division is led by the AI within the limits of the order; any order of your own takes command back.
- Faster AI ship design: the generator stops after an attempt that fails on the hull itself, the AI designs only on its newest hulls, and finished generator designs are kept as shared designs and reused.
- Historical parts mode (off by default): parts only in their era and for the nations that had them.
- Optional naval-film look through ReShade (GitHub only, off by default).

## Next

1. Historical ship classes in the designer for the AI and the player (about 150 classes in the package, 1996 classes in the data set; the builder continues with cruisers, then destroyers and torpedo boats).
2. Historically plausible wars: conflicts following the real rivalries of each era instead of random pairings.
3. Torpedo tube and casemate weights compared with real mounts.
4. Radar premium calibration from battle data.
5. Fleet orders on the campaign map (readiness, shadowing, escort) — mechanics shared by player and AI, with a simple AI commander.
6. Ship trade: orders in foreign yards without an alliance, selling ships instead of scrapping, offers from other nations.
7. Naval intelligence: silhouettes and data of foreign ships limited by intelligence quality and design age.

## Later

- Government periods per nation, national traits, an event system; sea-control radius of ports and more convoy battles; blockades.
- Admirals with personalities; a report for auto-resolved battles; garrison supply; battle replays.
- Scenarios: historical campaign starts (1905, 1914, 1922, 1936/1939), "what if" campaigns and single historical battles, loaded from the F10 panel without using the save slots.
- Compatibility of the modded game with macOS through Wine, as one portable package.

## How the plan is tested

Every item is first released in the beta line, played in my own campaign and in automated test battles, then watched in player reports. See [Beta testing](Beta-testing) for what is under test right now and the screenshots from the sessions.
