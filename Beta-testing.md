# Beta testing

_Current beta: **1.2.69-beta.9** (24 October 2026). Download: [GitHub pre-release](https://github.com/KlaudiuszLedwoch/Iron-Admiral/releases) or the beta file on [Nexus](https://www.nexusmods.com/ultimateadmiraldreadnoughts/mods/66). Switch *Beta updates* in the F10 panel to follow the line in-game._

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
| beta.9 | Partial-penetration damage raised to the upper end of the sourced range; hit types per calibre in the battle summary | measuring in the next battles |

## What I am watching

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
