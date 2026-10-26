# In-game help: Iron Admiral - new mechanics

_Reference: Iron Admiral 1.2.75-beta.18 (DIP_GG_Fixes 1.11.302) / stable 1.2.74.1, 26 October 2026._

_This page mirrors the chapter **Iron Admiral - new mechanics** of the game's built-in Help (main menu / Esc -> Help), 22 sections, as they stand in the newest beta. It is generated from `payload/Mods/help.csv` and `English.lng` in the [repository](https://github.com/KlaudiuszLedwoch/Iron-Admiral) at every release; a chapter added in a beta may not be in the stable line yet._

## 1. Iron Admiral - what is different

*Iron Admiral* extends DIP The Great Game with a campaign and battle AI add-on, a deeper economy and historical data changes. This chapter outlines the new mechanics so that you can use them; the full list with reasons is in CHANGELOG_EN.txt in the Mods folder.

- Battle AI - how the enemy fights
- Your ships in battle
- Crews, surrender and prizes
- Campaign AI and diplomacy
- Minor nations and conquest
- Treasury crisis
- Inflation, credit and growth
- Series production - how to order ships
- Research, ships and technology
- Treasury panel, reports and settings
- Fog of war

The add-on writes what it does to MelonLoader/Latest.log - useful when something looks odd.

## 2. Battle AI - how the enemy fights

*Torpedo charges.* Enemy torpedo boats, destroyers and light cruisers go for your battleships and heavy cruisers to get into torpedo range. When they start depends on their torpedo range and on how much faster they are than the target. Out of torpedoes or badly damaged, they withdraw.

*No free kills.* A division that cannot outrun your pursuit stops fleeing and fights. Slow, damaged ships are detached so that the rest keeps its speed.

*Capital ships act too.* An enemy battleship or cruiser with torpedoes and a speed edge closes in; when it is outranged or cannot penetrate your armour, it shortens the distance instead of dying at long range.

*Target selection.* Guns prefer damaged targets in range, heavy guns aim at the heaviest enemy ships, secondary guns watch the nearest torpedo threat.

*National doctrines.* Each navy fights in its own style - some keep range and line, others charge with torpedoes and accept losses, others fight only with an advantage.

*What it means for you:* screen your capital ships, keep destroyers ready to break up torpedo attacks, and do not expect a beaten enemy to run away quietly. *Since 1.2.54 - fleet battle doctrine:* the enemy battle line moves up first and its destroyers attack once the lines are engaged; a clearly weaker enemy sends its torpedoes first and its valuable ships withdraw under cover of the cheaper ones. Destroyers with reload torpedoes turn away, reload and return. Cruisers guard their battleships, support their destroyers and pin your line from the other flank. Fire is spread over several targets. Each navy and period has its own doctrine (Mods\battleDoctrines.csv). During battle, a dispatch about a ship appears briefly above it.

## 3. Your ships in battle

*Scout charge.* Your own torpedo boat, destroyer and light cruiser divisions set to *Scout* use the same torpedo charge logic as the AI: they close in, fire and pull back when empty or badly hit.

*Torpedo lane.* Your ships hold their torpedoes while a friendly ship is in the line of fire.

*Smart targeting.* Ships without a manual target pick targets the same way as the AI: damaged ships first, heavy guns on heavy targets, secondaries on torpedo boats. A manual order always takes precedence.

*Panic.* Badly damaged ships with green crews may break off on their own - yours and the enemy's.

## 4. Crews, surrender and prizes

*Experience matters more.* The gap between green and veteran crews is much wider than in the base game: veterans shoot, aim and repair far better, untrained crews far worse. Training is worth its money.

*Surrender.* Well-trained crews fight on longer before striking their colours; green crews give up sooner.

*Prizes.* A ship that surrenders in a campaign battle is captured by the winner if the winner still has ships in the battle. It goes into repair with a green crew and brings its design with it, so you can build more of the type.

## 5. Campaign AI and diplomacy

*AI navies that keep building.* An AI power short of money builds cruisers instead of leaving its yards empty; it spends freely on research only while it has a surplus and cuts research when it runs a deficit, so it saves up for ships. It does not expand shipyards while in deficit.

*Balance of power.* When your fleet grows far stronger than any rival, AI powers may receive emergency naval funding - but only nations that are solvent.

*Diplomacy with consequences.* Relations worsen much faster than they improve; provocation and expansion build friction quickly and wars can cascade. Keeping an empire in check is meant to be hard.

*Economic collapse.* A nation whose economy collapses gets a grace period before it is dissolved.

## 6. Minor nations and conquest

*Sovereign minor nations* have their historical territories back and are stronger than in the base game - watch their alignments, they matter.

*Fleets change hands.* When a nation loses the province its ships are in and has no other port to flee to, or when it is dissolved, its ships pass to whoever takes the port instead of being scrapped. Captured ships bring their designs.

## 7. Treasury crisis

A great power whose treasury stays in debt must act. Three historical remedies exist:

*War loan* - the debt is cleared and money is credited at once; it is repaid over years with interest, and a bankruptcy is remembered by the lenders.
*Money printing* - cash at once, but inflation rises sharply and the public grows restless.
*Fleet cuts* - no new money and no new battleships or battlecruisers for a time, but cheaper upkeep.

The AI chooses by its situation (at war it borrows or prints, in peace it cuts first). You get a dialog.

*Bankrupt navies build cheap ships:* a broke AI power orders no capital ships and builds cruisers, destroyers and torpedo boats instead.

## 8. Inflation, credit and growth

*Inflation* is a yearly rate that raises the price of everything you pay for - building, upkeep, research, all of it. It is a surcharge at the current rate, not a growing price level: when inflation falls, prices fall back with it, and budgets stay in today's money. Deflation is possible and makes things cheaper.

*What raises it:* borrowing, printing money, grants, reparations, loot and other sudden windfalls - the larger they are compared with the size of your economy, the stronger the effect. Printing money is far worse than borrowing.
*What lowers it:* cutting your spending and time - without new shocks inflation settles back to a normal low level. Research slows a rising inflation; only large spending cuts push prices below zero.

*Credit has a price.* Loans cost the inflation rate plus a margin set by your *credit rating* - debt compared with your economy, deficits, war and a past bankruptcy all make it worse, and lenders ask even more when inflation runs very high. Inflation also eats into the real value of debt. *Savings keep their value* - unspent cash earns interest a little below inflation.

*Growth.* Investment in research and in shipyard expansion adds economic growth, with diminishing returns.

*Unrest.* High or sharply rising inflation makes the population restless.

The treasury panel (F8 on the campaign map), the Finances window and the monthly report show your figures.

## 9. Series production - how to order ships

*The first ship of a new class is a prototype:* it costs more and takes longer. Ships of the same design laid down after the prototype has been completed get cheaper and quicker to build the longer the series runs. Sisters ordered while the prototype is still on the slip are built at normal cost and time - nobody has built the type yet.

*Ordering a series together pays off,* and small ships that fit side by side into your largest dock are built much faster when ordered as a batch - torpedo boats gain a lot, a battleship that fills the dock nothing.

*Sister ships are cheaper to keep in service.* A long pause without building the design makes the yards forget the experience.

*Shipyard workload:* an idle yard takes orders on better terms, an overloaded one charges more and delivers later.

Refits follow the same logic.

*Example - 30 destroyers:* order all 30 at once and you pay for an expensive prototype plus 29 ships at full price and full time. Order one prototype, wait until it is commissioned, then order the other 29 together - they come out markedly cheaper and in a fraction of the time.

## 10. Research, ships and technology

*National research.* Each great power researches some fields faster and others slower, following its historical strengths - for you and for the AI alike.

*Gunnery.* Armour penetration is recalculated from ballistic physics and checked against historical tables; rangefinder advances raise long-range accuracy much more than in the base game, as they did in reality.

*Ships.* Treaty-era tonnage limits apply to capital ship hulls, radar helps at night and in bad weather, and many hull and armour limits were corrected so that the AI can design working ships.

Research is slower and the economy tighter than in the base game - choices matter.

## 11. Treasury panel, reports and settings

*Treasury panel* - press *F8* on the campaign map to show or hide it: inflation and its causes this month, what prices, interest, loan and savings mean for your monthly budget, your growth bonus, your credit rating, the series status of ships under construction and a table of the great powers.

*Finances window* - the Annual inflation and Inflation losses fields show the current figures.

*Monthly report* - a short treasury summary after each turn with warnings for important events. It can be switched off from the report itself.

*Updates* - at game start the mod checks for a newer version and offers a Download button; nothing is downloaded without your click.

*Settings* - press *F10* anywhere in the game to open the mod settings panel: every new mechanic, grouped by battle AI, crews and prizes, campaign AI, economy, diplomacy and information, with an ON/OFF switch and a short description. A click applies and saves at once. Fine tuning of the numbers stays in UserData/MelonPreferences.cfg, section [DIP_GG_Fixes].

*Problem report* - F10, tab *Tools*, button *Create problem report*: one zip on your desktop with the logs, your mod settings and a check of your Mods folder. Attach it to your post when something goes wrong; the mod sends nothing by itself. Optional usage counters stay on your PC - the mod asks once at the first start.

## 12. Fog of war

*Strategic map.* Foreign task forces are shown only as well as your reconnaissance allows that month: era (wireless, direction finding, aircraft, radar), your reconnaissance technology and intelligence budget compared with the other powers, distance from your nearest port, and your own task forces nearby - a stationary group patrols a wider area, cruisers and destroyers act as scouts. A force you know well is drawn where it is; one known poorly is drawn in roughly the right place without a route; one nobody has found is not drawn at all.

*Contact reports.* The battle window and the window of an enemy group show the enemy as reported: ship types can be wrong and ships can be missing. Light ships in your own force make the report better.

*In battle.* A detected enemy ship is not yet identified. Until one of your ships closes in, it is an *Unidentified ship (large / medium / small)*, then a *Probable ...?* - which can still be wrong - with no name, class icon or details. Night, bad weather and smoke shorten the identification range.

*The enemy is in the same fog:* the AI judges your force by what it has seen and identified. A force at sea that nobody has found cannot be intercepted - by you or by the AI.

Every part can be switched off in the settings panel (F10, group *Fog of war*).

## 13. Custom battles: where the ships come from

For every ship of a custom battle the game looks in three places, in this order.

*1. Shared designs* - the designs in your Designs folder. Iron Admiral puts its historical classes there (real ships rebuilt from historical data, saved only when the game accepts them) together with the Shippack designs, and your own designs count too. When a historical class of the nation exists for the battle year, it is taken first.

*2. Pregenerated designs* - predefined design files. Iron Admiral ships none: the game's own built-in ones were made for technologies that DIP removed, so none of them can load. The *Pregenerated* button in the custom battle screen is therefore *Off* when the game starts, and the game skips this step instead of spending time on designs that fail.

*3. The ship generator* - builds a new ship for the nation and year when nothing above fits.

*What to do:* keep *Shared Designs* on to fight with historical classes. Turn *Pregenerated* on only if you have installed predefined design files made for DIP yourself; it stays on until you quit the game. To keep it on for good, use the setting *CustomBattlePregenerated* in the settings panel (*F10*).

## 14. Division orders in battle

*The orders panel* sits at the top of the battle screen and folds away. Select a division and give it an order with the buttons or with *Alt+1* to *Alt+7*: *Screen* (stay with the capital ships and break up torpedo attacks), *Scout* (go out, report, pull back when pressed), *Torpedo* (close to torpedo range, fire, withdraw to reload and come back), *Free action* (fight what it can beat at 0.7 of its own gun range, or hunt), *Hunt* (chase a chosen target), *Finish off* (go for enemy ships that are already badly damaged - with torpedoes against ships its guns cannot sink - while keeping clear of undamaged enemies; with no crippled enemy in sight it waits by the main body) and the game's own movement.

*Tags.* The order in force is shown above the division and on its card. A move or retreat order you give by hand takes command back from the mod until you set an order again.

*Torpedo evasion.* Your ships turn away from torpedoes they have sighted, timed by their turning circle and speed - not before the torpedoes are seen.

*Range tags.* With a division selected, identified enemy ships carry a small distance tag above their class label, measured from that division.

*Dispatches.* A short dispatch about a ship appears above it when something happens to it - torpedoes launched, a division breaking off, a surrender.

## 15. Ballistics from physics and technology

*Range is what the shell reaches.* A gun's range is no longer a number from a table. The shell leaves the muzzle at the velocity of the gun as built - calibre, barrel length and gun generation (Mk) as you researched them - with the weight and the nose shape (blunt, pointed, streamlined) of the shell technologies your navy has. The mount can elevate as far as its generation allows: Mk 1 13.5 degrees, Mk 2 15, Mk 3 20, Mk 4 30, Mk 5 45. The range is the distance that shell flies at that elevation, drag included. A 15-inch Mk 3 gun reaches about 22 km, as HMS Warspite did at 20 degrees; a Mk 4 mount at 30 degrees about 30 km.

*Beyond that range* a shell keeps the physical arc: a shot at an extreme range plunges steeply instead of flying the game's flat line.

*Historical shells.* Muzzle velocity and shell weight follow the real guns of each calibre and generation (gaps between known guns interpolated); drag comes from range tables of real guns (15"/42, 5"/51).

*HE against thin plating.* A high-explosive shell that meets plating thinner than a quarter of its calibre blows through it and bursts inside instead of on the surface.

*Barrels* rise to the elevation of the shot you see.

*Penetration from physics.* What a shell pierces follows from the speed and the angle at which it strikes: belts and turret sides by Okun's formula for face-hardened armour, decks by Thompson's F-formula with Okun's standard F, checked against the published figures of the US 8-inch gun. The gun window shows these values for every range, with the striking speed and angle.

*What it means for you:* the range shown in the designer is the real range of your guns with your technologies; research of shells and mounts lengthens it, not the calendar.

## 16. Occupied lands - decisions

*Province by province.* When a great power holds foreign core lands, each province is decided on its own: keep it under garrison, grant it autonomy, or pay its population. The window for each province appears when the question arises, and waits while the game shows a message of its own.

*The AI decides too*, every month and for every province it holds, starting with the provinces closest to autonomy.

*Costs.* Garrisons and payments cost several times what they did; a long occupation drains the treasury. Relations with the nation whose lands you hold fall within the game's range of -100 to +100.

## 17. Lost territory

*No great power forgets its lands.* The provinces a nation held at the start of the campaign and its national core lands count as lost territory while another nation holds them - Austria-Hungary restored with two provinces, France without Alsace, any power that lost a war.

*Every month* the holder of lost territory is thought worse of (less when the holder is an ally). An AI power joins a war the holder is already fighting once the attitude is hostile, or declares war itself when its fleet is clearly stronger than the holder's. At war, its army attacks a lost province next to its own land. A won war returns up to two lost provinces at the peace, ports first.

*Weights.* A core province counts in full, a colony half, a jewel in the crown such as India three quarters (the most developed quarter of the world's provinces). A single lost colony is a grievance, not a cause for war; two colonies or one core province are.

*For you:* the same rules apply to your own lost provinces - your relations with the holder fall and your army attacks them when you are at war.

## 18. Technology diffusion and catch-up

*Known technologies spread.* A technology that other navies already have is researched faster, the more navies know it and the further behind the researcher is; a technology ten years ahead of what anyone else has is researched at half speed. This applies to you and to the AI.

*Catch-up.* A great power far behind the average level of the fields (below 70 percent) receives a technology known to every other power each turn; one somewhat behind (below 85 percent) every second turn. The technology arrives fully researched.

*Why.* In the period navies watched each other closely; what one fleet fielded, the others had within a few years. It also keeps the AI navies from fighting the 1930s with the hulls of 1905.

*Research speed by nation* stays: each great power researches some fields faster and others slower, as its history had it.

## 19. The AI's ship designs

*Current hulls.* The AI designer uses only hulls whose technology is among the newest it has for the ship type, and designs it finished are kept and reused on later turns. A failure on a hull is remembered and that hull gets fewer attempts for a while.

*Limits as history had them.* On a battleship or battlecruiser hull the designer's main calibre and the number of main turrets follow the hull's tonnage - 12-inch guns and six turrets on a 20,000-ton hull, 16-inch and four turrets on a 40,000-ton one - and the secondary battery is limited in number. Where a hull cannot take its full main battery, the next attempt may carry one turret fewer instead of giving the hull up.

*Making weight.* A design that comes out overweight loses light guns first - smallest calibre first, in pairs, the secondary battery keeping at least four mounts - before the armour is cut, and a small weight asymmetry (under one percent of handling penalty) no longer throws the attempt away.

*Shared designs.* The AI also draws on shared designs - Iron Admiral's historical classes and the Shippack - when one fits the nation and year; unknown technologies in a design are skipped on loading.

*Historical weights.* Battleship machinery is heavier and cruiser machinery lighter per horsepower than in the base game, fuel for range follows real ships, secondary mounts and casemates weigh what the period's did.

## 20. Ship trade and refits for buyers

*Selling ships.* A ship you sell to another navy is remembered. After some years in foreign service the buyer may ask for a refit of that ship.

*Three answers.* You can refit it in your own yards at a premium, sell the buyer a licence to do it in theirs for a share of the cost, or decline - a refused request costs a little goodwill, and a request left unanswered for three months lapses.

*Yard work* is paid monthly while it lasts; the *Refits* tab of the ship trade window lists requests and jobs in progress.

## 21. AI divisions in battle - spacing and doctrine

*Spacing.* AI divisions keep a sea room between ships of one and a half times the game's default and avoid collisions, so a line of battle no longer fights board to board.

*Doctrine.* Each navy and period fights by its own doctrine (Mods\\battleDoctrines.csv): the battle line moves up first and the destroyers attack once the lines are engaged; a clearly weaker force sends its torpedoes first and withdraws its valuable ships under cover of the cheaper ones; destroyers with reload torpedoes turn away, reload and return; cruisers guard their battleships and pin your line from the other flank; fire is spread over several targets.

## 22. Torpedo settings and targets in battle

*Settings.* Before it was fired, a torpedo of the period was set either for a short, fast run or for a long, slow one; from the First World War some navies added an extreme-range setting for firing into a battle line. Which settings a ship has depends on her navy and on the torpedo propulsion technology she carries - the numbers come from the navies' own torpedoes of each generation (some navies had a single setting for a long time). *Choosing.* AI ships, and your ships left on Auto, take the fastest setting that still reaches the point where the torpedo meets the target, with a safety allowance; the extreme-range setting is used only against a battle line beyond the long range. A ship with loaded tubes and a possible shot fires first and resets the tubes afterwards. *Your orders.* The torpedo setting strip below the division orders sets the selected ship's division; with Shift held it sets only that ship; Auto gives the choice back. *Cost.* A change resets the tubes: they are ready again about a minute later (F10, Battle AI). Every change is reported in the battle dispatches. *Modifiers.* The torpedo diameter and the propulsion type now multiply each other instead of adding up, so a setting keeps its share of the range whatever the diameter. The old Fast propulsion component works like the standard one. *Target priorities.* The torpedo targets strip below it lists the ship classes (BB, BC, CA, CL, DD, TB, TR); click them in order of importance - the first click is the most important. The tubes of the division then aim at the nearest enemy of the most important class within their range, and a division under the Torpedo attack order charges the nearest enemy of that class. With no listed class in reach the ship chooses as before; a target you give a ship yourself is kept. Shift sets one ship only, Clear removes the list. Classes are those of the contact reports, so a ship not yet identified may be of another class than reported. AI ships keep their own rules (F10, Battle AI: TorpedoTargetPriority).

