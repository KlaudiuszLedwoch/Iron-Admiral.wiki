# Frame rate - what costs what

_Reference: Iron Admiral 1.2.79-beta.12 (DIP_GG_Fixes 1.11.2320), 25 December 2026. The effect measurements below are from beta 419 (18 November 2026)._

## Measured cost of the mod's effects

The same battle of 6 ships at 3840x2160, each group of Iron Admiral effects switched on alone (frame rate from the third minute of the battle):

| Effects on | fps |
|---|---|
| none | 35-45 |
| sea (haze, foam, mist, lightning, weather) | 37-38 |
| hull (steel, rust, ship and camera rock, deck over water) | 37 |
| long wake | 30-38 |
| foam along the hull | 32-36 |
| side spray and bow slam | 30-36 |
| fire glow and debris | 43-48 |

No single effect dominates any more.

## Game settings that help

- **Shadow Details High -> Medium** - every shadow-casting object is extra draw work for the processor; the biggest processor saving in battles with many ships.
- **Anti Aliasing 8X -> 2X or Off, with FXAA on** - mostly a graphics card cost, but 8X at 4K is very expensive and FXAA already smooths the edges.
- **VSync** - keep it on: it caps the frame rate at the screen refresh and adds no work.

## Mod settings (F10)

- **AdaptiveQuality (#328)** - when the frame rate stays below the floor for 3 s (default 45 fps) the picture steps down one level:
  1. lighter mod effects (fewer flak and smoke puffs, no steel sheen)
  2. mod effects off (hull foam, wake, mist, fire glow and others)
  3. shadows at half distance
  4. no shadows
  5. less detail far away
  6. the 3D scene drawn at 1920x1080
  7. the 3D scene drawn at 1280x720

  Your anti-aliasing setting is never changed (since beta 795). Steps 6 and 7 are used only where the graphics API supports dynamic resolution; with DirectX 11 they are skipped, and the log says so.

  The order tiles, squadron cards, labels and windows of the mod are drawn on top at full resolution and stay sharp. Above the upper value (60 fps) for 12 s it steps back up. A step that gives no frames is skipped (resolution steps when the processor is the limit, effect steps when the graphics card is). Everything returns when the battle ends.
- Independent of the frame rate, the mod's sea effects are dropped when the camera is far from the ships: some from 1.5 km, the rest from 4 km.
- **VisualCloudsGpu** (F10 580, on by default since 1.2.79-beta.9): the graphics card draws the smoke of anti-aircraft shells, burning ships and burning oil. The picture stays the same, the processor has less to do in battles with much smoke. If the card cannot do it, the processor draws the smoke as before.
- The frame counter (**FpsCounter**) shows next to the number whether the processor (CPU limit) or the graphics card (GPU limit) holds the frame rate back.
- Short of frames in a large battle: **VisualHullFoam** and **VisualWake** off give the most.
- Off by default since December 2026: **VisualHullCaustic** (light reflected from the water on the hull) and **VisualSeaMist** (the low haze above the wake).

Most of the processor time in a battle goes to the game itself - the number of ships and shells at once. Graphics settings change that only a little.

Still slow? Post the log as described in [Reporting problems](Reporting-problems).
