# Beta testing

_Current beta: **1.2.69-beta.45** (24 October 2026). Download: [GitHub pre-release](https://github.com/KlaudiuszLedwoch/Iron-Admiral/releases) or the *Beta updates* switch in the F10 panel (the beta is not on Nexus). Switch *Beta updates* in the F10 panel to follow the line in-game._

Reports: the Nexus Posts tab or GitHub Issues. Attach `MelonLoader\Latest.log` saved right after the problem; the log contains the mod's own battle summaries (hit rates, ballistics, hit types, generator times), which is what I calibrate from.

## What the 1.2.69 betas change

| Build | Change | Status |
|---|---|---|
| beta.1–beta.2 | Occupied lands: the player decides province by province (one window each), no longer one window that always proposed the same province | tested in my campaign (Germany 1921), works |
| beta.3 | Refit of a ship that already exists above the current displacement maximum is allowed at its own displacement | awaiting a refit of such a ship |
| beta.4 | Relation losses from occupation and risings kept within the game's −100..100 range (a value pushed to −101 was treated by the game as corrupt and no war could follow) | fixed; war declarations to be confirmed |
| beta.5 | Occupation costs raised several times (garrison burden and the *Pay* option) | balance under observation |
| beta.6 | AI ship design: early stop after a failure on the hull itself, newest hulls only, finished generator designs kept as shared designs, shorter generator log | first turns: hull filter and kept designs confirmed in the log; generator times being measured |
| beta.7 | Division orders panel moved to the top of the battle screen and foldable; a design is kept only when the game accepts it as valid | works |
| beta.8 | Extreme-range shells (beyond what the physical model reaches at 45°) fly a long, plunging arc instead of the game's flat one | awaiting a long-range battle |
| beta.9 | Partial-penetration damage raised to the upper end of the sourced range; hit types per calibre in the battle summary | replaced by the damage-path count in beta.25 |
| beta.10–beta.20 | Division orders: tags above divisions, active button highlighted, Hunt order (Alt+6), scout ranges out with hysteresis; torpedo evasion timed by turning radius and speed, only after the torpedoes are sighted; a move order from the player takes command back; enemy torpedo launches reported only once sighted; range tags under identified enemies; battle world-speed compression in the ballistics; gun barrels rise to the elevation of the shot | works; barrel pitch fixed in beta.26 |
| beta.21–beta.25 | HE shells blow through thin plating up to a quarter of their calibre; shell drag refitted to real range tables (15"/42, 5"/51); historical muzzle velocity and shell weight per calibre and gun generation (gaps interpolated); hit types counted on the damage path | measuring in the next battles |
| beta.26–beta.35 | Range from physics and technology: muzzle velocity from the researched technologies, mount elevation per gun generation (13.5–45°), range = what the shell reaches at that elevation; division card shows the order in force; Free action fights or hunts; range tags from the selected division; start hulls of 1890 fall under the newest-hull rule for the AI designer; shared designs load with unknown technologies skipped; generator may fit one main turret fewer instead of giving a modern hull up; monthly fleet age report | AI designs now on current hulls; range values under review |
| beta.36–beta.41 | AI occupation decisions for every province each month; decision windows wait for the game's own popups; technology diffusion and catch-up (known technologies cheaper, far-ahead ones dearer, free known-to-all technologies for powers behind); MelonLoader console no longer freezes the game when clicked; capped AP shells by shell technology; prize crews from the winner's crew pool; AI divisions keep their distance | first turns under observation |
| beta.42–beta.45 | Catch-up technologies now marked researched; AI designer's main calibre capped by hull tonnage as history had it (12" up to 20,000 t … 17" up to 52,000 t) — the full generator log had shown 15–16" guns and 8" casemates chosen for a 24,000 t hull and four minutes of failed weight reduction; ship parts left on the campaign map without their ship (green turrets at map scale) logged and hidden; lost territory: every great power works to win back the provinces it held at the campaign start — worse relations with the holder, war when strong enough or when the holder is at war already, land offensives, provinces returned at peace | first session: 154 of 298 hulls capped, generator succeeding on bb_1/bc_1/cl hulls within 20–100 s; the rest under observation |

## What I am watching

- **AI fleet age.** The monthly `[FleetAge]` report: in 1922 the AI powers had hull technologies of 1895–1919 against the player's 1936. Technology diffusion (beta.38) should close part of the gap; the report will show whether "newest hull unlocked" moves.
- **Ranges after the physics rule.** 5-inch Mk 3 about 14 km, 8-inch Mk 4 about 22 km, 279 mm Mk 4 about 30 km instead of the game's 41–44 km; muzzle velocity and shell shape come from the technologies, the elevation from the gun generation.

- **Hit rates by range and technology.** Target: 1920s optical fire control at 10–16 km around 2–4% per heavy shell; WWII radar 10–15%. Last battle (cruisers, 1922): 11-inch at 10–16 km 2–4%, 5-inch at 6–10 km 3–4% — in range.
- **Damage per hit.** In the last cruiser action of ~15,000 recorded hits only 5% were full penetrations; 48% were blocked, 17% partial, 15% over-penetrations, 14% ricochets. The per-calibre breakdown added in beta.9 will show how much of this is small guns against armour and how much is heavy shells.
- **Generator times.** Before: a failed design took up to 190 s (four attempts, all failing the same way). Now the attempt count is cut after a structural failure and old hulls are skipped.
- **Occupation balance** after the cost increase: whether the AI starts granting autonomy or paying, and how the player's treasury reacts.

## Screenshots from the test sessions

Cruiser action, Germany 1922, beta.6. The division orders panel in its old place in front of the ship cards (moved to the top of the screen in beta.7):

![Division orders panel](images/beta-1.2.69-division-orders-panel.jpg)

Firing at 41.8 km with 11-inch guns, 1% hit chance. Beyond 30 km the shells still flew the game's flat arc — fixed in beta.8 (long, plunging arc):

![Extreme range 279 mm](images/beta-1.2.69-extreme-range-279mm.jpg)

Point-blank action at 0.2 km, 80% hit chance; the enemy cruiser's panel is fully visible only this close (fog of war in battle):

![Point-blank cruiser action](images/beta-1.2.69-point-blank-cruiser-action.jpg)
