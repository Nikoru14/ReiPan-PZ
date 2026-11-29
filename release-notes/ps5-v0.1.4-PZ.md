## ReiPan PS5 v0.1.4-PZ

Two new controls for the over-the-shoulder camera. The same controls are in
ReiPan v0.1.6-PZ for Windows.

## New

- **Quick turn** (over-the-shoulder camera, on by default): hold the left
  stick towards the camera, **then** press run. The camera swings round
  behind Rei and she keeps running that way while the stick stays held. Run
  already held when you pull the stick back just runs towards the camera, as
  before. **Options → Camera → Quick turn** turns it off.
- **L3 run** (over-the-shoulder camera, off by default): clicking the left
  stick runs too, and Square still does; L3 with R3 still opens the overlay. **Hold** runs while L3 is held;
  **Toggle** starts running on a click and stops when you let go of the stick
  or click again. While running with L3, pulling the stick back and pressing
  Square still quick-turns. **Options → Camera → L3 run**.
- The README now documents every over-the-shoulder camera feature and setting.

Everything from v0.1.3a-PZ is unchanged.

## Installing

Only the European version of the game works: **Project Zero 3, SLES-53825**.

1. Copy the `PPSA39393` folder to `/data/homebrew/` on the console (or
   `homebrew/` on a USB drive) for ShadowMount+ to mount, replacing the old
   one. It appears on the home screen as **ReiPan PS5**.
2. Copy your disc image (`.iso`) to `/data/ReiPan/`. A copy of the disc's
   files works too: `IMG_BD.BIN` with `ZERO3.FHD` beside it.
3. Start it. If it does not find the game, the first screen says where to put
   it; copy it there and choose **Look Again**.

Settings, saves and the shader cache in `/data/ReiPan/` carry over from
earlier versions. Please include `reipan.log`, and `crash.log` if there is one, when
reporting a problem.

## Known issues

- There is no on-screen keyboard and no file browser, so PS2 save transfer is
  not available on the console.
- HD font replacements cannot be added: the title's `resources/` folder is
  read-only on the console.
