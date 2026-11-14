# Development plan

_Reference: Iron Admiral 1.2.78-beta.219 (DIP_GG_Fixes 1.11.1101) / stable 1.2.77.8, 10 November 2026._

_The order changes when player reports show something more urgent; bug fixes always go first and reach both lines._

## The rule behind the historical overhaul

Wherever a historical source exists, the historical value is used first — without softening it for balance. If the game becomes harder or strange somewhere as a result, the rest of the game is recalibrated around history, not the other way round. Every change gets its own switch in the F10 panel. Everything works by the **technology fitted to each ship**, never by the calendar year; where a historical table is indexed by year, the historical year of the technology from the game data is the anchor. Radar and the gun generation (Mk) are accounted for in every aspect they influenced in reality.

## Done and in the stable line (1.2.74)

- Physical ballistics: time of flight and angle of fall from the gun, its mount generation and the shell; historical muzzle velocity and AP shell weight per calibre and gun generation; shell shape from the shell fitted and the shell technologies; range from the elevation of the mount.
- Hit chance and dispersion by fire-control and radar technology.
- Penetration from physics in battle (belt and decks), written into the game's own penetration table; armour quality measured against Krupp cemented armour; belt penetration fitted to published data for guns from 5 to 16 inch.
- Historical damage model: the damage of a penetration from the shell's bursting charge and the place it burst; shells passing clean through do a share of that by place; HE shells blow through thin plating.
- Battle orders: division orders (Screen, Scout, Torpedo attack, Free action, Hunt; Finish off in the beta since 1.2.75-beta.6 - next: cover the retreat, keep formation with the flagship, autonomy limits), torpedo run settings and torpedo target priorities, gun orders for the main and secondary batteries, deliberate aiming at close range; scouts head for reported smoke; escort first, transports after.
- Occupied lands, lost territory, technology diffusion and catch-up, refits for the buyers of the player's ships, AI ship designer limited by displacement.

## In the beta now (1.2.75 line)

- Battle log with the damage actually dealt.
- Battle dispatches in the navies' own languages.

## Next

1. **Penetration on screen = penetration in the hit.** The gun window shows the physical penetration in every language since 1.2.75-beta.5; the penetration estimator on hovering an enemy ship is still the game's. Then into the stable line. Guns of 6 inch and smaller are then recalibrated against published data.
2. **AI estimate of penetration from the same physics.** In the beta since 1.2.75-beta.5: the AI decides whether it can pierce a belt from the same numbers the shells use, with its largest gun, so it no longer turns away from fights it would win. Then into the stable line.
3. **Damage of shells passing clean through** — still low against the war damage reports in most places; to be revisited with the battle logs.
4. **AI ship designs: torpedo armament.** Destroyers with the torpedo tubes their period carried, light cruisers with the best torpedoes available.
5. **AI retreat and ammunition** — whether running out of ammunition should be a reason to break off.
6. **Wars and coalitions:** opportunist nations join a war against a power already in a serious war only while it pays; others take the weaker side or wait.
7. Historical ship classes in the designer for the AI and the player (the builder continues with cruisers, then destroyers and torpedo boats).
8. Fleet orders on the campaign map (readiness, shadowing, escort) — mechanics shared by player and AI.
9. Ship trade: orders in foreign yards, selling ships instead of scrapping, offers from other nations.
10. Naval intelligence: silhouettes and data of foreign ships limited by intelligence quality and design age.

## Later

- Historically plausible wars: conflicts following the real rivalries of each era instead of random pairings.
- Torpedo tube and casemate weights compared with real mounts; radar premium calibrated from battle data.
- Compatibility of the modded game with macOS through Wine, as one portable package.
- Government periods per nation, national traits, an event system; sea-control radius of ports and more convoy battles; blockades.
- Admirals with personalities; a report for auto-resolved battles; garrison supply; battle replays.
- Scenarios: historical campaign starts (1905, 1914, 1922, 1936/1939), "what if" campaigns and single historical battles, loaded from the F10 panel without using the save slots.

## How the plan is tested

Every item is first released in the beta line, played in my own campaign and in automated test battles, then watched in player reports. Automated tests run only on the released stable build or the current beta. See [Beta testing](Beta-testing) for what is under test right now.
