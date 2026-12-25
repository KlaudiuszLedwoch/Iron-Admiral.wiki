# Naval aviation

_Reference: Iron Admiral 1.2.79-beta.7 (DIP_GG_Fixes 1.11.2315), 25 December 2026, for the carrier hulls and their guns; 1.2.79-beta.14 for the Carrier Island. The other sections were last checked on 1.2.78-beta.1015, 16 December 2026, except where they name a newer version._

Iron Admiral adds aircraft to the battles: spotting seaplanes off the catapults, carrier torpedo strikes and torpedo bombers flying from shore bases. All of it is in the current beta and can be switched off in the F10 panel. The pictures on this page are screenshots taken by the mod in test battles.

![A spotting seaplane leaves the catapult](images/naval-aviation-catapult-launch.jpg)
*A spotting seaplane leaves the catapult of a British battleship.*

## Spotting aircraft

**Which ships carry one.** There is no catapult part to place in the designer. A ship carries a spotting aircraft by itself when all of these hold:

- it is a battleship, battlecruiser, heavy or light cruiser;
- it displaces at least 10,000 tons;
- it was designed in 1922 or later;
- in a campaign, your nation has researched Shipboard Catapult (Naval Aviation); in a custom battle, the battle is in 1922 or later.

**What it does.** In daylight it is fired off the catapult shortly before the main battery opens fire; the dispatch log reports "spotting aircraft catapulted". While it is up, it reports the fall of shot beyond what the ship's own control top can see. Hit chance starts to rise at about 12 km and reaches the full bonus at about 18 km: +10 % with the catapult, +25 % with Aerial Gunnery Spotting (custom battles from 1925). There is no bonus at night or when no aircraft is up. Switches: NavalAviationSpotting (F10 183), NavalAviationSpotterPlanes (F10 185).

- Battleships and cruisers with a catapult launch a spotting seaplane when the weather allows it (wind up to Beaufort 4 - above that the seaplane could not be recovered).
- The seaplane reveals enemy ships within its sight, for both sides - it lifts the fog of war like a ship would.
- Torpedo bombers on a strike also report what they see while they are in the air.

![A spotting aircraft over the battle area](images/naval-aviation-spotting-aircraft.jpg)
*The spotter climbs away to look for the enemy beyond the horizon.*

## Air strikes in the campaign

- Both the player and the AI can be attacked. A strike is possible in a day battle with battleships, battlecruisers or cruisers - not in every one: the chance grows with the size of the battle.
- **Carrier strikes** need the carrier technology. A carrier in the battle sends the strike her air group and flight deck allow - a large carrier launches a large strike (since beta.438 there is no cap of aircraft per wave). Strikes without a carrier in the battle (support from a carrier at sea) follow the era and the national doctrine: 1-3 waves, from 2 aircraft early on to 15 (USA, Britain), 24 or 40 (Japan) per wave in the 1940s.
- **Shore-based strikes** come from ports within reach of the battle (120 km early, up to 750 km in the 1940s), with the aircraft of the time: Short 184, Swordfish, Beaufort, Hampden torpedo bomber and Beaufighter.
- **Weather** decides whether aircraft fly at all: early aircraft need light wind and good visibility, aircraft of the 1940s fly in much worse weather. Rain and storms ground them.
- If the target sinks, the remaining aircraft of the wave pick another one.

![Torpedo bombers run in on a Japanese battleship](images/naval-aviation-torpedo-drop.jpg)
*Torpedo bombers drop at low level; the torpedo tracks run towards the target.*

![A torpedo spread from both sides](images/naval-aviation-torpedo-spread.jpg)
*A spread dropped from both bows leaves little room to turn away.*

![A torpedo hit](images/naval-aviation-torpedo-hit.jpg)
*A hit - the target slows down and burns.*

![The view from a bridge](images/naval-aviation-bridge-view-hit.jpg)
*Some shots are taken from the bridge of a ship in the line.*

![A target under attack](images/naval-aviation-shore-wave-run-in.jpg)
*A battleship under attack by a shore-based wave.*

## Aerial torpedoes by technology
Since 1.2.79-beta.3 (not in the stable version 1.2.78.2). How hard an aerial torpedo hits and how often it fails depends on the aerial torpedo technology of the nation that flies the aircraft. The rule is the same for the player and the AI. In custom battles the level follows the year of the battle.

| Level | Technology | Warhead (as TNT) | Fail on hitting the water |
|---|---|---|---|
| 1 | Experimental Aerial Torpedo | 72 kg | 40% |
| 2 | 18-inch Aerial Torpedo | 145 kg | 40% |
| 3 | Modern Aerial Torpedo | 170 kg | 25% |
| 4 | Air Tail Stabilisers | 170 kg | 15% |
| 5 | Heavy Aerial Warhead | 225 kg | 15% |
| 6 | Torpex Filling | 370 kg (247 kg of Torpex) | 15% |
| 7 | Drag Ring and Shroud Ring | 408 kg (272 kg of Torpex) | 3% |

The warheads follow real torpedoes (NavWeaps). The failure rates of levels 1 to 6 are assumptions of the mod, no source gives them; at the end of the war good runs of the US Mark 13 "approached 100 percent". Of the failed torpedoes about half sink or run cold, the others leave their course. The damage follows the game's own rule for torpedoes, since 1.2.79-beta.4 also in battles where no ship has torpedo tubes: the torpedo protection of the ship hit, her design and the angle of the hit decide.

## Dive bombers

Carrier strike waves include dive bombers where the nation flew them: the United States, Japan, Germany and Britain in the late 1930s, and the other nations from 1936 with a small share. The share of fighters and dive bombers follows each navy's historical air groups. The carrier designer has buttons to set the shares yourself in tenths (CarrierAirMix); AI designs keep the historical mix. Dive bombers come in at about 3,000 m, dive steeply and release at about 600 m. The bomb hits the deck or the upper works, with accuracy from about 15 % in the 1920s to about 35 % around 1940; heavy flak lowers it. General-purpose bombs burst on deck, while later semi-armour-piercing and armour-piercing bombs can go through a deck. An armoured flight deck stops most bombs; a wooden deck lets them into the hangar. Turrets and barbettes are almost immune. Switch: CarrierDiveBombers (F10 341).

## Aircraft and anti-aircraft fire in battle

- **National aircraft:** each nation flies its own fighters, dive bombers and torpedo bombers of the year. Where no model of the exact type exists yet, the battle shows the nearest model of the same role and era, painted in the nation's colours under its markings.
- **Squadron cards:** your squadrons appear as cards above the bottom bar (Strike, Return, choose the target); enemy squadrons in the air are shown as icons.
- **Anti-aircraft fire:** every ship defends itself with its own anti-aircraft guns. More and newer AA mounts shoot down more aircraft; a ship stripped of its AA by gunfire is easier prey.

**Which guns fire at aircraft.**
- **Under 4 in:** fire at aircraft directly, always.
- **4 to 5.5 in:** fire directly as dual-purpose guns once your navy has the high-angle director technology (campaign: the third anti-aircraft technology; custom battles: from 1930). Before that, they only join the splash barrage.
- **Over 5.5 in:** never fire at aircraft directly. They only add to the splash barrage against low-flying torpedo planes.
- **Light guns:** from the light automatic guns technology (campaign: the fifth anti-aircraft technology; custom battles: from 1937), every ship also has light 20-40 mm mountings that are not drawn: one per 4,000 t, at most 12.

**Giving your aircraft a target.**
1. Click the squadron card in the bottom-right row. The squadron strip opens.
2. Click an enemy ship, on the water or by its icon. Its name appears in the Target cell.
3. Press Strike. With no enemy selected, the squadron attacks the nearest one.

Return sends the squadron back to its carrier. Fighters also have CAP (a patrol over the carrier) and Escort (one button for each of your strike squadrons). An enemy you cannot see cannot be selected.

**When carriers do not launch.** Aircraft do not take off at night, in poor visibility, or in wind above the limit of their period: about Beaufort 4 for the aircraft of the 1910s, Beaufort 6 in the 1920s and Beaufort 7 from the 1930s. A wave held back by night or weather is tried again when conditions improve. Aircraft already in the air do not turn back when the weather gets worse.

## Pilots, training and aces (beta.439)

Your naval air arm is as good as its pilots. Every nation has a pilot skill - green, trained, veteran or elite - shown with the reserve of trained pilots in the CV tab (P on the campaign map).

- **Training and the budget.** The Naval Aviation slider pays for schools, flying hours and spare aircraft. A higher budget trains pilots to a higher standard and builds up the reserve; a low one leaves the schools short. A whole year at the full budget turns green pilots into trained ones, and no school makes a veteran. The budget no longer cuts the size of a carrier's strike.
- **Combat.** Training gives a lot, but real fighting is something else. Pilots who survive their first battles learn fast; after about ten battles they are veterans. Skill does not grow evenly: for a long time little works, then almost everything does. Green pilots are shot down far more often by flak and fighters and seldom hit; veterans come home and hit; in the air a better pilot wins most fights, and an elite pilot against a green one wins almost all of them.
- **Losses.** Every aircraft lost takes its pilot with it. The gap is filled from the reserve; when the reserve is empty, green pilots fill it and the whole air group gets worse. Losing your veterans in one great battle sets your air arm back by many months - as happened to Japan in 1942, when its prewar cadre of about 800 pilots was lost at Midway and Guadalcanal.
- **Aces and strike pilots.** Fighter victories are credited to named fighter pilots of your nation - famous fighter aviators of its history. A pilot with five aircraft shot down becomes an ace and is promoted as his score grows. Dive bomber and torpedo pilots - famous strike aviators of each nation - are credited with their hits, the ships they sank and their combat missions. The dispatch log reports new aces, ships sunk by a named pilot and famous pilots killed in action. The CV tab lists the 30 best fighter aces, dive bomber pilots and torpedo pilots of all nations.
- **Where the shape comes from.** The US Navy's fighter school (TOPGUN) raised its kill ratio in Vietnam from 2.42:1 to 12.5:1 by training alone; studies of fighter pilots found that those who survive ten combat sorties are much more likely to go on surviving, and most pilots who were shot down never saw their attacker. The exact numbers of the game are my estimate built on these points.
- Switch: *PilotSkill* (F10 #468).

## Budget and number of aircraft (beta.108)

Naval aviation has a budget of its own - the fourth slider in the game's **Finances** window, next to Tech Budget (it appears once you have a carrier or shore aviation technology).

- **100%** is the historical cost of the naval air arm: about 1.5%, 3.5%, 7% and 11.5% of the fleet maintenance as the carrier technology grows (from the British Navy Estimates and the US Navy aviation budgets). The slider goes from 0 to 200% in steps of 10; the cost appears in the expense list as "Naval Aviation".
- The **aircraft strength** (100% = the standard air arm of your technologies) follows the budget by at most 10 points a month: aircraft and crews take time to buy and train, and an air arm without money wears out slowly.
- The strength sets the strikes from carriers outside the battle and from shore bases: aircraft per wave x the strength, fewer waves below 100%, a lower chance of shore strikes and weaker air reconnaissance. Below 10% there are no aircraft to send. A carrier in the battle is not cut by the budget (beta.438).
- Every aircraft shot down in a campaign battle is lost from the strength.
- The AI spends by doctrine: Japan 150%, USA 130%, Britain 100%, Italy 90%, France 80%, Germany 70%, the others 80%.
- Switches: *NavalAviationBudget* (#214), *NavalAviationBudgetStep* (#215, 10 points a month), *NavalAviationBudgetPool* (#216), *NavalAviationBudgetAi* (#217).

**Land-based aircraft.** The Naval Aviation slider in the Finances window (0-200% of the historical upkeep) sets the strength of all naval aviation: carriers and shore-based strikes together. Numbers per port and a mix of aircraft types for land-based aircraft do not exist yet.

## Carriers as ships

Since the 1.2.78 beta ([issue #104](https://github.com/KlaudiuszLedwoch/Iron-Admiral/issues/104) - building carriers as real, sinkable ships) the carrier is a ship of your fleet, not a ship "beyond the horizon".

- **Designer:** eight carrier hulls of their own ship type (CV), each with its own model.
- **Cost:** a carrier costs three times as much to build and five times as much to keep as a surface ship of its size - the air group, its crews and fuel are part of the bill.
- **Campaign:** a carrier at sea supports battles of its own forces within its strike radius and reports enemy forces around it. A carrier strike from the campaign map is a battle of its own: it has to be fought or auto-resolved before End Turn, and an auto-resolved strike damages the target ships and costs aircraft just like a fought one.
- **Battle:** a carrier keeps beyond the enemy's gun range and flies off its air group in waves. A carrier sunk, burning out or surrendered flies off no more waves. A hit in the hangar while aircraft are being prepared is worse the more aircraft and fuel are aboard. A carrier division you have given an order keeps it; a carrier never closes on a distant enemy on its own.
- **Aircraft losses:** aircraft shot down are lost from the air group and replaced over the following months.
- **AI:** nations that cannot build carriers yet order them from friendly nations that can.

It builds on ChonkE's [CV Barebone Modification](https://github.com/XxChonkExX/Ultimate-Admiral-Dreadnoughts-CV-Barebone-Modification) (MIT).

**Carrier hulls (since 1.2.79-beta.7).** Every aircraft carrier has a hull with a model of its own, in its real shape: USS Langley (technology Seaplane Carrier), Hosho (Seaplane Carrier, Japan only), Soryu (Flying-Off Deck), USS Lexington (Capital Ship Conversion), Graf Zeppelin (Carrier Task Group), HMS Illustrious (Armoured Hangar), USS Essex (Fast Carrier Task Force) and Shinano (Fast Carrier Task Force, Japan only). Only researched technologies count, never the year. A hull of another nation is offered until a nation has researched one of its own of the same or a later technology. The old hulls, borrowed from cruisers, are gone: when an older campaign is opened, ships and designs on them get a ready new design on the nearest new hull. There is no way back, and an older version of the mod cannot open the campaign once it is saved.

**Guns on the carriers (since 1.2.79-beta.7).** The guns that were part of the models are gone. In their places, on the galleries at the edge of the deck and beside the island, are mounts for your own guns from 2 inches up. A carrier from beta.5 or beta.6 with guns on the old places gets the ready design of the same hull when the campaign is loaded.

## Carrier designer and mount places (betas 863-872)

A carrier is designed like any other ship: pick a CV hull, set displacement, speed, armour and the air group (fighters, dive bombers, torpedo bombers), then open Main Towers, place the **Carrier Island** and add the guns, at least one. The funnel is built into the island, so there is nothing to choose in the funnel list. The island needs no technology. Since 1.2.79-beta.14 the designer says so when it is missing.

**Mount places (until 1.2.79-beta.6).** Each carrier model can have mount places of its own - where the island, secondary towers, funnels, guns and casemate guns stand on that model. A model with a mount file uses only those places; they follow the model when the hull changes size. A model without a file keeps the mount places of its hull.

**Mount editor (until 1.2.79-beta.6)** (F10 > Ship design > switch 510 "CarrierMountEditor", off by default):

- Open a carrier in the designer; the panel "Carrier mounts" appears. Buttons < and > step through all carrier models.
- Choose the kind of place: Island / tower, Sec. tower, Funnel, Gun centre, Gun side, Barbette, Casemate.
- Alt + left click on the model adds a place; with "Pairs on both sides" on, its mirror place on the other side is added and moves with it.
- Alt + right click selects a place. Drag the handles to move it: red across, green up and down, blue along the ship. "Turn 90" turns it, "Delete" removes it.
- The marker shows what stands there - an island block, a funnel, a gun with its barrel, a casemate.
- "Save file" stores the places of the model in `Mods\IronAdmiral_Models\<model>.mounts.csv`. "Save and send to the author" also sends the file to me, so it can go into the mod.

Video: [Carrier mount editor](https://youtu.be/_k2ybvMP7-4) (2 min) - setting the mount places of Graf Zeppelin. It shows the carrier models before 1.2.79-beta.7.

[![Carrier mount editor](https://img.youtube.com/vi/_k2ybvMP7-4/hqdefault.jpg)](https://youtu.be/_k2ybvMP7-4)

## Changes of early December 2026 (betas 795-828)

- **Weather grounds aircraft.** No strike flies in a storm. The wind a strike can still fly in depends on the aviation technology of the nation, not on the calendar year; for the newest aviation in the game the limit is wind force 7 on the Beaufort scale. The same rule holds in custom battles.
- **Air hits on the hull.** A bomb that gets through the deck, an aerial torpedo, a hangar explosion and a mine now wreck the struck hull section and kill crew. Before beta 804 such a hit on a carrier was lost. How hard an aerial torpedo hits is explained in [Aerial torpedoes by technology](#aerial-torpedoes-by-technology).
- **Bombs that do not get through the deck** burst on the upper works: one tower, funnel or light gun mount takes part of the damage.
- **Carrier-only fleets.** When no ship in a battle carries torpedo tubes, the aircraft drop their own aerial torpedoes; waves are no longer cancelled.
- **Parts on carrier hulls.** Parts that floated above a carrier are lowered onto the carrier model the mod draws.

## Screenshots

Videos of air strikes (6 November 2026): [Videos](Videos).

With *AirStrikeScreenshots* switched on (off by default) the mod takes screenshots of the spectacular moments (strikes, catapult launches, heavy hits, sinkings). They are saved in `UserData\IronAdmiral\screens`, with a JPG copy in `screens\jpg` that can be dragged straight into a GitHub comment, and added to the game's Steam screenshot library. Switches: *AirStrikeScreenshots*, *ScreenshotsJpg*, *ScreenshotsToSteam*.

## Switches

| Switch | What it does |
|---|---|
| NavalAviationCampaignStrikes | Air strikes in campaign battles |
| NavalAviationShoreStrikes | Strikes from shore bases |
| AirStrikeScreenshots | Screenshots of the spectacular moments |
| ScreenshotsJpg | JPG copy of every screenshot |
| ScreenshotsToSteam | Screenshots also in the Steam library |

Found a problem? See [Reporting problems](Reporting-problems).
