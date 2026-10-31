# Armour layers: one thick plate or several layers?

*Page started 31 October 2026, Iron Admiral 1.2.76-beta.127. Work in progress - tracked in [issue #116](https://github.com/KlaudiuszLedwoch/Iron-Admiral/issues/116). The numbers measured in the game will be added here as the tests run.*

This page explains a change I am preparing to the citadel armour (the inner belts and inner decks of the designer). It goes against what the game's own tooltips tell you, so I want the reasons out in the open before anything changes in battle.

## The question

You have so many tons for the belt. Is it better to put them into one thick outer belt with thin inner layers behind it - or a thinner outer belt and thick inner layers?

## What the game says today

The designer's tooltips give the game's rule:

- **1st inner belt:** "counts as being 2.2 times thicker than the set value, and forces the game to re-roll a successful penetration of the main belt against this layer."
- **2nd inner belt:** "counts as 3 times thicker than the set value, and forces the game to re-roll a successful penetration of the first inner belt against this layer."
- **1st and 2nd inner deck:** the same rule for the decks - the 1st inner deck counts 2.2 times, the 2nd inner deck 3 times its set value, each with a re-roll of a successful penetration of the deck above it.

So in the game a millimetre of inner belt is worth 2.2 or 3 millimetres of main belt, and every layer gives the defender another roll. Under these rules thick inner layers are the better buy. Iron Admiral does not change this yet: its physical penetration (see [Penetration table](Penetration-table)) works on the main belt and the deck; the citadel layers are still decided by the game's rule.

## What physics says

A shell that meets several plates has to defeat each of them in turn; every plate takes energy from it, and it reaches the next one slower. That part is true and every layer counts.

But a plate's resistance grows faster than its thickness. In the usual ballistic formulas (de Marre's law and its descendants used for naval armour) the velocity needed to get through a plate rises roughly with the thickness to the power of about 0.7, so the energy rises with about the power of 1.4. Split one plate into layers of the same total thickness and the layers together take less energy than the single plate:

| Total 300 mm as | Energy taken, compared with one 300 mm plate (approximate) |
|---|---|
| one plate of 300 mm | 100 % |
| two plates of 150 mm | about 75 % |
| three plates of 100 mm | about 65 % |

*The exponent and the percentages are a simplification from the general ballistic formulas, not a measurement from the game; they show the direction and the order of size.*

That is why the navies of the dreadnought and treaty era put their weight into one thick, face-hardened belt, with thin splinter bulkheads behind it (the "all or nothing" scheme).

## Where layers do pay

Layers are not useless - but not for the reason the game gives them.

- **Decapping.** A capped armour-piercing shell (from about the 1910s) carries a soft cap that helps it through face-hardened armour. A thin outer plate strips that cap. Nathan Okun puts the thickness needed at about 0.08 of the shell's calibre: from about 0.0805 calibre the cap is always removed, whether the plate is penetrated or not ([NavWeaps, tech-045](https://navweaps.com/index_tech/tech-045.php)). Behind it, the main plate meets a decapped shell and resists it much better. The decapping mainly matters against face-hardened armour at less than about 45 degrees obliquity.
- **A shell damaged or turned by the first plate** meets the next plate in worse shape - it may hit at an angle or break up.
- **A fuze started on the first plate** can burst the shell between the layers, before it reaches the magazines or the machinery.
- **Splinters** from a hit on the main belt are caught by the bulkheads behind it.

## Historical schemes

- **All or nothing** (US standard-type battleships from the 1910s, most treaty battleships): one thick belt over the vitals, little or nothing elsewhere, thin splinter protection inboard.
- **Littorio class (Italy):** a 70 mm homogeneous outer plate, a 250 mm gap filled with a cement foam ("Cellulite"), then the 280 mm cemented main belt, the whole inclined at 11-15 degrees; the outer plate and the filler were meant to help decap AP shells ([Wikipedia: Littorio-class battleship](https://en.wikipedia.org/wiki/Littorio-class_battleship)).
- **South Dakota and Iowa classes (USA):** an inclined internal belt behind the outer hull plating; by Okun's rule the outer plating of South Dakota (1.25 in) could decap shells up to about 15.5 in, that of Iowa (1.5 in) up to about 18.6 in ([NavWeaps, tech-045](https://navweaps.com/index_tech/tech-045.php)).

## Weight

The answer also depends on what each layer costs in tons. An inner belt is a different plate from the main belt - its height and length decide its weight. Iron Admiral 1.2.76-beta.127 measures this in the game: for every design opened in the designer, the log line `[ArmorWeight]` gives the tons of +10 mm on each armour zone and the effective millimetres per ton with the game's own factors. The results will be added here.

## What I am preparing (not in the game yet)

Planned for the citadel layers in the physical penetration ([issue #116](https://github.com/KlaudiuszLedwoch/Iron-Admiral/issues/116)):

1. Each plate resists on its own: the shell's velocity after one plate is what it has for the next - no 2.2x or 3x factor.
2. A thin outer plate (about 0.08 calibre or more) removes the cap of a capped AP shell; the plate behind then counts against a decapped shell.
3. A shell that went through a plate may be turned or damaged, and its fuze may burst it between the layers.
4. The weight of each layer follows its area.

Expected result: layers still pay - a thin decapping plate in front of a thick belt, or a thick belt with thin splinter bulkheads behind - but thick inner layers stop being two or three times stronger than the same thickness in the main belt. Designs built for the game's current rule, mine and the AI's alike, will have weaker citadels after the change; it will come with a switch, a changelog entry and an update of the in-game help.

## Measurements from the game

### Weight per 10 mm (designer, Iron Admiral 1.2.76-beta.127)

German heavy cruiser *Kormoran* (design of November 1921, 17 974 t), measured with the game's own weight function:

| Zone | Thickness | +10 mm costs | Game factor | Effective mm per ton |
|---|---|---|---|---|
| Main belt | 200 mm | 53.7 t | 1x | 0.19 |
| 1st inner belt | 90 mm | 25.0 t | 2.2x | 0.88 |
| Main deck | 45 mm | 35.9 t | 1x | 0.28 |
| 1st inner deck | 20 mm | 23.8 t | 2.2x | 0.92 |
| Fore belt | 120 mm | 40.9 t | 1x | 0.24 |
| Aft belt | 120 mm | 43.7 t | 1x | 0.23 |

In the current game a millimetre of the 1st inner belt costs less than half the weight of a millimetre of the main belt, and then counts 2.2 times: ton for ton it gives about **4.7 times** the protection of the main belt. Even with no bonus factor at all it would still give about twice the millimetres per ton - the inner belt is a smaller plate - but against physics those millimetres would be worth less than the same in the main plate (see above).

German battlecruiser *Bayern* (42 661 t, Iron Admiral 1.2.76-beta.128). The last column uses the spaced-plate formula below:

| Zone | Thickness | +10 mm costs | Protection per ton vs main zone, game rule | Same, physics |
|---|---|---|---|---|
| Main belt | 310 mm | 123.6 t | 1.0x | 1.0x |
| 1st inner belt | 153 mm | 125.2 t | 2.2x | 0.74x |
| 2nd inner belt | 122 mm | 95.1 t | 3.9x | 0.90x |
| Main deck | 100 mm | 95.6 t | 1.0x | 1.0x |
| 1st inner deck | 60 mm | 120.8 t | 1.7x | 0.65x |
| 2nd inner deck | 48 mm | 93.4 t | 3.1x | 0.76x |

On *Bayern* a millimetre of the 1st inner belt weighs as much as a millimetre of the main belt; on *Kormoran* it weighed less than half. The weight of a layer is therefore not a fixed share of the main belt. Whether it depends on the hull, the ship type or the thickness is being measured.

### The formula behind the "physics" column

For homogeneous plate, the de Marre fit gives the velocity needed to defeat a plate as roughly V ~ T^0.7, so the energy needed grows as T^1.4. If the energies of the plates add up, plates T1, T2, T3 act like one plate of

`T_equivalent = (T1^1.4 + T2^1.4 + T3^1.4)^(1/1.4)`

This is the spaced-plate formula Nathan Okun uses for the de Marre case ([NavWeaps: multiple vs single plate](https://navweaps.com/index_nathan/multiVsSinglePlate.php)).

- *Bayern's* belt of 310 + 153 + 122 = 585 mm of steel acts like about 442 mm of single plate. The game values the inner layers at 153 × 2.2 = 337 mm and 122 × 3 = 366 mm, each with its own roll.
- One extra millimetre on layer i adds (Ti / T_equivalent)^0.4 mm of equivalent plate. For *Bayern* that is 0.87 for the main belt, 0.65 for the 1st inner belt and 0.60 for the 2nd; the game's factors are 1, 2.2 and 3. The physics column is this value divided by the weight per millimetre, relative to the main zone.
- In Okun's 5 in + 2 in example against a solid 7 in plate, the pure spaced de Marre case gives about 85 % of the solid plate, his laminated-plate formula about 93 % and the older US Navy rule about 79 %.

*Hits on ships with inner layers ([Layers] lines) will be added after the battles.*

---
Sources: [NavWeaps - Nathan Okun's technical articles](https://navweaps.com/index_nathan/index_nathan.php), [NavWeaps tech-045 (decapping)](https://navweaps.com/index_tech/tech-045.php), [Wikipedia - Littorio-class battleship](https://en.wikipedia.org/wiki/Littorio-class_battleship), [Wikipedia - Spaced armour](https://en.wikipedia.org/wiki/Spaced_armour).
