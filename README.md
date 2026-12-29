# PetalPop

A cozy pastel top-down dodge & blast survival arena game for Android.

## Gameplay
- **Controls**: Drag anywhere on screen for the floating virtual joystick; your blossom sprite automatically blasts the nearest foe.
- **Dash**: Tap **DASH** to zip safely through enemies with brief invulnerability and a petal trail.
- **Enemies**:
  - *Pebble Puff* (lavender) — waddles straight toward you
  - *Berry Hopper* (coral) — telegraphs a dotted line, then leaps
  - *Thistle Sprite* (sky blue) — fires glowing berry orbs
  - *Acorn King* (mini-boss every 3 waves) — crowned brute with radial shots that splits into mini pebbles
- **Level Up**: Collect mint, honey, and peach dew gems to pick from **9 Blossom Boost upgrades** (*Twin Petals, Honey Fire, Power Seed, Petal Orbit, Breeze Dash, Dewey Magnet, Sprout Heart, Swift Paws, Bloom Nova*).
- **Features**: Cozy Web Audio synth chimes (with mute toggle), native Android haptics, persistent high score & best wave, pause/resume & auto-pause on app switch, works 100% offline.

## Build Locally
```bash
./gradlew assembleRelease
```
The signed APK is generated at `app/build/outputs/apk/release/app-release.apk`.
