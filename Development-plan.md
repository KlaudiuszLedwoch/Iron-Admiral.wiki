# Development plan

_Reference: Iron Admiral 1.2.78-beta.310 (DIP_GG_Fixes 1.11.1222) / stable 1.2.77.9, 15 November 2026._

_The order changes when player reports show something more urgent; bug fixes always go first and reach both lines._

## The rule behind the historical overhaul

Wherever a historical source exists, the historical value is used first — without softening it for balance. If the game becomes harder or strange somewhere as a result, the rest of the game is recalibrated around history, not the other way round. Every change gets its own switch in the F10 panel. Everything works by the **technology fitted to each ship**, never by the calendar year; where a historical table is indexed by year, the historical year of the technology from the game data is the anchor. Radar and the gun generation (Mk) are accounted for in every aspect they influenced in reality.

## In the beta now (1.2.78 line)

- **Carriers as ships** - see [Naval aviation](Naval-aviation): carrier hulls and historical designs, air groups, strikes from the campaign map, losses and replacements.
- **Submarines** - a submarine designer with submarine hulls, torpedo tubes and up to two deck guns; the submarine keeps only its own conning tower.
- **Mines** - a "Lay mines" order for task forces with minelayers on the campaign map, ports mined by nations with minelayers, campaign minefields on the battle map and minesweepers clearing a lane. Mine values follow the laying nation and year and sit in an editable file. Port and battle mines are still off by default while they are tested.
- **Naval treaties** - no penalty for staying outside from 1937, limits end for every power in September 1939; a nation outside can sign later.
- **Invasions** - a colony is defended by its own garrison, not by the whole home army.

## Next, in this order

1. Carriers, submarines and mines finished and tested in campaigns.
2. **Citadel** - armour layers judged plate by plate instead of the game's fixed multipliers (see [Armour layers](Armour-layers)), then the citadel and its buoyancy by historical thresholds, then longitudinal bulkheads as a research item.
3. Politics: governments that set goals and decide on war, admirals and their traits.
4. An economy that follows history.
5. The technology tree as one piece, at the end.

## Later

- Historically plausible wars following the real rivalries of each era.
- Fleet orders on the campaign map (readiness, shadowing, escort), blockades.
- Naval intelligence: what you know of foreign ships depends on intelligence and design age.
- Scenarios: historical campaign starts and single historical battles.

## How the plan is tested

Every item is first released in the beta line, played in my own campaign and in automated test battles, then watched in player reports. Automated tests run only on the released stable build or the current beta. See [Beta testing](Beta-testing) for what is under test right now.
