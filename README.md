# Armed Cyclist

A first-person shooter played from a bicycle on a Wahoo KICKR smart trainer:
pedalling moves you through Chinatown, over a bridge and around the Lower East Side.

Started 19 December 2026.

Notes and research live in the gnomon vault `armed-cyclist`
(`~/projects/gnomon-vaults/armed-cyclist`).

## Play

Play it in Chrome or Edge at https://gerardjlynn.github.io/armed-cyclist/ (nothing to
install). Or run it from this folder:

1. Close Zwift or the Wahoo app (the KICKR talks to one app at a time).
2. Open `index.html` in Chrome or Edge. Safari and Firefox have no Web Bluetooth.
   If the Bluetooth picker does not appear when opening the file directly, serve it:
   `python3 -m http.server 8000` in this folder, then open http://localhost:8000
3. Click **Connect Wahoo Kickr**, pick the trainer, then **Start riding**.
   Or click **Play with keyboard** to try it without the bike.

The start and pause screens list the controls, and the first ride shows hints on screen
(how to pedal, aim, shoot and dodge) until each has been done once.

Controls: pedal to move, mouse to aim, hold click to fire, A/D to move across the
road, Esc to pause. Keyboard mode: hold W to pedal (about 220 W), Shift+W to sprint
(about 450 W).

Gamepad (optional, easier to reach from the saddle): right stick aims, right trigger
right bumper or A fires, left stick moves across the road, Start pauses, pressing the right stick
looks straight ahead. A also resumes and restarts.

## Testing on a real trainer

After a ride, pause (Esc) or wait for the game-over screen and click **Copy ride
report**. It copies plain text: what the trainer answered when asked for control, the
first data packet, how many grade commands were sent and refused, any disconnects, and
the ride's numbers. It includes the browser version, the trainer's name and the gamepad's
name. Paste it into a message. That report is how a ride on someone
else's bike gets reviewed.

## What's in it

- One file, `index.html`. Three.js 0.170 loaded from the jsdelivr CDN (needs internet),
  pinned with an integrity hash (checked by Chrome and Edge 127 or later; older browsers
  load it unchecked).
- Two scenes, chosen on the start screen (the choice is remembered; changing it reloads
  the page). The city is the default; the other is a 4.4 km road through country hills
  in daylight, with grades of about 3% at the median and 13% at most.
- The city: a 4.5 km loop of streets at early evening: Chinatown (lanterns, shop signs, a
  gate), a suspension bridge, then the Lower East Side. The city is drawn by the script
  itself; there are no image files, and it is the same city every time. It is a made-up
  street plan in the style of the neighbourhood, not a map of it.
- City grades: about 1.6% at the median and 4.6% at the steep end. The bridge climbs at up
  to 7.4% and there is a shorter hill on the Lower East Side. Speed comes from real
  cycling physics (rider weight + 9 kg bike, grade, rolling resistance, wind drag).
- Once a second the current grade is sent to the KICKR, scaled by "Hill feel", with the
  same rolling resistance and drag numbers the game uses.
- If the trainer drops, the game tries to reconnect 20 times (a minute or more); the
  keyboard works meanwhile. Pausing sets the trainer to a flat road.
- Aim help: a shot counts when it passes within about 2 degrees of a target, and the
  cross turns yellow when it is on one, red on a hit.
- Drones hover ahead and fire. Red hunters chase from behind. Blue rings restore the shield.
- Shield recharges in proportion to watts. Above 130% of FTP, Overdrive: no blaster heat.
- A wave every kilometre: drones come more often and fire more often, hunters get faster.

Status: tested in a headless browser with a fake trainer and a fake gamepad
(19 December 2026). Not yet ridden on a real KICKR or played with a real gamepad.
