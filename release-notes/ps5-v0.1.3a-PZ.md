## ReiPan PS5 v0.1.3a-PZ

Three fixes from tester reports. The same fixes are in ReiPan v0.1.5a-PZ for
Windows.

## Fixes

- **The spirit stones circled their sockets while the Camera Obscura
  charged**, instead of turning in place. They now turn in place as on the
  PS2.
- **Developing a film in the darkroom showed the photo at once**, with only
  the blur playing. The photo now dissolves in through the undeveloped film
  in growing patches, as on the PS2.
- **The room went black or white at some spots while Kei hid.** His light
  hit a division by zero that the PS2 turns into "no light" but a PS5
  turned into invalid colours. The lighting now stays steady, as on the PS2.

Everything from v0.1.3-PZ is unchanged.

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
