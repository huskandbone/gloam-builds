# Gloam

Lighting for FINAL FANTASY XIV, added inside the game's own frame: before the game's exposure and before your own
ReShade preset. Darker nights, softer shadows, lamp light, fog, water, bounce light and skin, one row each, each with
its own strength and advanced settings.

> **A passion project, shared as it is.** Gloam is made for one screen and one taste, and it is shared for the few
> people who asked for it. It isn't meant for everyone, it isn't finished, and it isn't advertised anywhere. Things
> will change between versions and some places will look wrong. There's no support and no promise of updates. If that
> sounds like trouble, this isn't the plugin for you, and that's fine.

## What you need

- FINAL FANTASY XIV on Windows with Dalamud (XIVLauncher).
- **ReShade with full add-on support**, already working in the game. Gloam doesn't install ReShade for you.
- A graphics card with room to spare. Gloam does real work every frame.

Your own ReShade preset keeps working: Gloam draws before it. If you use the iMMERSE shaders, Gloam can hand their
Launchpad the game's own surface directions (a switch in the panel).

## Install

1. In game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste this link, press **+**, make sure it's ticked, then **Save and Close**:

   ```
   https://raw.githubusercontent.com/huskandbone/gloam-builds/main/repo.json
   ```

3. Type `/xlplugins`, search for **Gloam**, and press **Install**.
4. Type `/gloam`, open **Setup check**, and press **Put it in**. That copies Gloam's ReShade add-on
   (`Gloam.addon64`) into your game folder.
5. **Restart the game.** ReShade only loads add-ons as the game starts. Setup check tells you when it's running.

After an update, Setup check may offer **Update it**: press it and restart the game once more.

## Using it

`/gloam` opens the panel. Each row is one piece of the lighting; switch it off, turn its strength down, or open its
advanced settings. Everything is on from the start. If a place looks wrong, switch pieces off one at a time to find
which one it is.

| Piece | What it does |
|---|---|
| Nights and moonlight | Darker, less blue nights outdoors; lamps, windows and fires keep their light |
| Sun and shadows | Softer shadow edges and small contact shadows |
| Lamps and windows | Lamp and window light spreads onto what's around it |
| Fog and light shafts | Mist that thickens with distance and weather; shafts of light round the sun |
| Sky and clouds | Drifting clouds and their shadows on the ground |
| Rain, snow and wet ground | Darker wet ground and puddles in rain; settling snow |
| Water | Sun and lamp light on the water, wet sand that follows the surf |
| Bounce light and soft shade | Colour bouncing off walls and ground; soft shade in corners |
| Skin, hair and eyes | Softer light on skin; sunlight through hair |

It works in GPose and cutscenes too, and the panel stays open there.

## Taking it out

1. Remove Gloam in `/xlplugins`.
2. Close the game, then delete `Gloam.addon64` from the game folder (the folder with `ffxiv_dx11.exe`), along with
   any `Gloam.addon64.old-...` copies beside it.

Gloam changes no game files and nothing in your ReShade preset.

## Good to know

- It costs frame time. The panel shows how much, piece by piece.
- After a game patch it may stop working until it's updated. Switch it off in `/xlplugins` if the game looks wrong.
- Use it at your own risk, like any third-party tool.

FINAL FANTASY XIV © SQUARE ENIX CO., LTD. Gloam is a fan-made plugin, not affiliated with or endorsed by Square Enix.
ReShade and iMMERSE belong to their own makers; Gloam is not affiliated with them.
