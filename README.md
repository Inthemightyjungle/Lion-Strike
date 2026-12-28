# Lion Strike: F-15SG

A 16-bit arcade shoot-'em-up: fly RSAF jets through 10 sorties over Singapore and defend the Lion City.

Four jets to fly: the F-15SG, the F-16C/D+, the F-35A and the A-4SU Super Skyhawk (the reward jet: finish the campaign flying the F-16).

<img src="screenshots/shot-city.jpg" width="24%" alt="Flying over Marina Bay"> <img src="screenshots/shot-coast.jpg" width="24%" alt="A warship between green islands, surf on the beaches"> <img src="screenshots/shot-storm.jpg" width="24%" alt="Forked lightning between storm clouds over a rough sea"> <img src="screenshots/shot-ocean.jpg" width="24%" alt="Above the clouds, the ocean far below">

<img src="screenshots/shot-jungle.jpg" width="24%" alt="Gun positions and a tank road beside a jungle river"> <img src="screenshots/shot-fort.jpg" width="24%" alt="Night attack on the fortress island"> <img src="screenshots/shot-strait.jpg" width="24%" alt="The destroyer Kris in the Singapore Strait, a broad wake behind it"> <img src="screenshots/shot-sub.jpg" width="24%" alt="The super submarine Leviathan on a dark sea at night">

**Play in your browser:** https://inthemightyjungle.github.io/Lion-Strike/

No sign-in and no download. It works on phones, tablets and computers.

## Keep it on your home screen
- **iPhone / iPad (Safari):** open the link, tap **Share → Add to Home Screen**.
- **Android (Chrome):** open the link and tap **Install app** on the title screen, or **⋮ → Install app**.
- **PC (Chrome / Edge):** click the install icon in the address bar.

It then launches full-screen like an app and keeps your saved progress. A minute or so after the first visit the maps and music are stored too, so it also works offline.

## The sorties
- Every sortie has its own long painted map. Guns sit in dug-in positions, tanks follow the roads and ships keep to open water.
- **Sea and sky:** waves roll across the water, surf breaks on the beaches and ships leave foam behind them. Clouds pass in layers above and below you. In the sortie 5 storm, lightning lights the clouds from inside and thunder follows. **Options → Flashes: OFF** keeps the lightning soft.
- **Ground targets:** fuel tanks, parked aircraft, trucks and radar domes can be destroyed for points and coins. Fuel tanks set each other off.
- **Kill chain:** kills without a pause raise the score: ×1.2 at 10, ×1.5 at 25, ×2 at 50.
- **Grade:** each sortie ends with a grade from C to S. Your best one shows in the hangar and on the sortie buttons.

## Boss rush
From the main menu, **Boss rush** sends you against all ten bosses back to back: **Normal** (sortie 1–10 strength), **Hard** (11–20) or **Impossible** (21–30). Hits carry over from boss to boss and the clock runs throughout. Your campaign is not affected.

- **Ranked:** everyone flies the same kit (the jet's own gun at full power, a Missile Rack and 4 bombs for every boss, no hangar parts or jet upgrades) with the F-15SG, F-16 or F-35A. Your best run on each difficulty goes on the online leaderboard: most targets first, then the fastest time.
- **Your loadout:** your own campaign jet and hangar parts, upgrades included. Not ranked.

## Controls
- **Touch:** drag anywhere to fly; tap the **BOMB** button (or put a second finger down) to drop a bomb.
- **Keyboard:** arrow keys to fly, **Space** for a bomb, **P** to pause, **Esc** to go back.

## Hangar
- **Change jet:** tap the ◀ ▶ arrows beside the jet, swipe left or right, or use the arrow keys. Locked jets show how to unlock them.
- **Fit parts:** tap a part in **MY PARTS** or **SHOP**, then tap a glowing slot, or drag it there. On a PC, right-click while holding a part to turn it.
- **Saves:** each jet has two slots to save and load its weapon layout.
- Tap the jet's name (top right) for its stats and upgrades.

## Play statistics
The game sends anonymous play statistics to the developer: a random ID for each device, play time, sortie results and scores. No names, accounts or personal details are collected. Ranked boss rush runs also send the callsign you type, which is shown to everyone on the leaderboard along with your jet, targets, time and score.

## What's in this repository
`index.html` is the game. `art/` holds the sprite pictures, `maps/` the painted maps, `music/` the soundtrack, `icons/` and `manifest.webmanifest` make it installable, and `sw.js` lets it run offline. Updating the game means replacing these files with a new build; players get the new version on their next launch.
