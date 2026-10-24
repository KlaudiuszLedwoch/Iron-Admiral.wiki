# In-game help: Iron Admiral - new mechanics

_This page mirrors the chapter **Iron Admiral - new mechanics** of the game's built-in Help (main menu / Esc -> Help). Updated with every release; current beta 1.2.69-beta.9. Source of truth: `payload/Mods/help.csv` and `English.lng` in the [repository](https://github.com/KlaudiuszLedwoch/Iron-Admiral)._

## 1. Iron Admiral - what is different

*Iron Admiral* extends DIP The Great Game with a campaign and battle AI add-on, a deeper economy and historical data changes. This chapter outlines the new mechanics so that you can use them; the full list with reasons is in CHANGELOG_EN.txt in the Mods folder.

[=] Battle AI - how the enemy fights
[=] Your ships in battle
[=] Crews, surrender and prizes
[=] Campaign AI and diplomacy
[=] Minor nations and conquest
[=] Treasury crisis
[=] Inflation, credit and growth
[=] Series production - how to order ships
[=] Research, ships and technology
[=] Treasury panel, reports and settings
[=] Fog of war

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

