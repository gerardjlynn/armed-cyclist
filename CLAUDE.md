# Armed Cyclist: notes for Claude Code

Browser FPS driven by a Wahoo KICKR over Web Bluetooth. Everything is in `index.html`
(HTML + CSS + one ES module script). No build step, no package.json.

## Layout of the script in index.html (top to bottom)
- Settings: weight, FTP, hill feel %, saved in localStorage key `armedCyclist`.
- `Trainer` class: Web Bluetooth.
  - FTMS service 0x1826: Indoor Bike Data 0x2AD2 (notify) gives power and cadence.
    Control point 0x2AD9: request control (0x00), start (0x07), then
    "set indoor bike simulation parameters" (0x11: wind int16 0.001 m/s, grade int16 0.01 %,
    crr uint8 0.0001, cw uint8 0.01 kg/m; crr and cw come from the constants `CRR`, `CDA`, `RHO`
    that the game's own physics uses). Writes are queued and each waits for the 0x80 reply.
    `command()` resolves to the answer: 1 ok, -1 no answer, -2 no control point, other refused.
    A reply only counts if its opcode matches the waiting command. `setGrade()` keeps only the newest
    grade waiting (`nextGrade`, `flushGrade()`), so a slow trainer never builds a backlog.
  - `connect()` picks the device; `attach()` opens the connection and subscribes, and is reused by
    `reconnect()` after a drop (20 tries, 3 s apart).
  - `note()` keeps a short log that `rideReport()` prints ("Copy ride report" on the pause and
    game-over screens).
  - Fallback: Cycling Power service 0x1818, measurement 0x2A63 (read only, cadence from crank revs).
  - Older KICKR firmware without FTMS would need Wahoo's own control characteristic; not done.
- World: two scenes, `buildCity()` and `buildHills()`; `settings.scene` picks one when the page loads
  (the start-screen menu saves the choice and reloads). Both call `layRoad(ctrl)` then
  `setHeights(fn)`, which fill the shared road arrays that `track()` reads. The hills scene is the
  original one (`hills(x, z)` height function, ground mesh, trees, arches).
- The city: `CORNERS` lists the street corners of the loop; the road is a closed
  Catmull-Rom curve through them with rounded corners (`curve`, sampled into `pts`, M = 4000).
  The sky is a dome that follows the camera (`skyDome`, hidden in the hills scene).
  `elev(s)` gives the road height (gentle waves, a hump over the bridge, a hill), then it is smoothed.
  `track(s, lateral)` returns position, tangent, right vector and grade at distance s; `zone(s)` says
  chinatown, bridge or les. `rnd()` is a seeded random number generator, so the city is the same on
  every load: use it, not `Math.random()`, for anything that builds the world.
  - Buildings: `makeFacade()` draws a tenement front on a canvas (windows, fire escape, shop, awning);
    every building using that drawing goes into one mesh. Plain walls and roofs are one more mesh.
  - Signs, lanterns, cars, lamps, trees and the skyline are instanced (`instances()`).
  - Sideways layout in metres from the centre line: riding lane to `ROAD_HALF` (6), parked cars to
    `CURB` (7.6), sidewalk to `FRONT` (11.5), then buildings.
- Bike (handlebars, front wheel), blaster attached to the camera, tracers, explosions, WebAudio sfx.
- Enemies: `spawnDrone`, `spawnHunter`, `spawnRing`. Hit tests are ray vs bounding sphere.
- Gamepad: `padInput(dt)` runs every frame (aim, dodge, fire, pause, restart). Standard mapping only.
- `update(dt)`: power -> physics -> trainer grade (1/s) -> camera -> shooting -> spawning -> enemies -> HUD.
- `window.__game` exposes state for testing in the console.

## Testing without the bike
- "Play with keyboard" on the start screen. `__game.trainer.parseIndoorBike(dataView)` can be fed
  fake FTMS packets from the console.
- A whole fake trainer can be made by replacing `navigator.bluetooth` with an object whose
  `requestDevice()` returns a fake device (EventTargets for the device and characteristics); a fake
  gamepad by replacing `navigator.getGamepads`. Both were used to test connect, drop, reconnect and pad input.

## Conventions
- Keep it a single file with no build step unless the owner asks otherwise.
- Use plain language in UI text and docs.
