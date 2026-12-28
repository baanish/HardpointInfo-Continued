# HardpointInfo-Continued

Shows what each hardpoint adds to your aircraft, right above it in the loadout screen: weight, drag and radar cross-section (RCS), loaded and empty.

This continues [Hardpoint Info](https://github.com/Appulcake/NO_HardpointInfo) by Appulcake, who has stepped away from modding and archived the repo. The original is under the MIT license, and so is this. Thanks to Appulcake for making it.

![A-19 Brawler loadout screen with a panel above each hardpoint](docs/a-19.png)

## What's fixed

- It works on Nuclear Option 0.35. The last version of the original was made for 0.34.
- The weights match what the game really adds. The original was off by more than 1 kg on 37 of 192 stock mounts.
- The panel hides while the cargo menu is open, so it doesn't cover it.

## What it shows

For each hardpoint, with everything it carries:

- RCS, mass and drag, both loaded and with the weapons gone
- on laser-guided weapons, how many targets the aircraft can lase and from how far
- on the targeting pods from Aryx's Weaponry Pack, what that pod adds
- the cost of the empty mount (off by default)

The aircraft's info panel also gets an Empty RCS line: its RCS once everything is fired.

It works with modded aircraft and weapons too:

![HF-30 Varun loadout screen with the same panels](docs/hf-30.png)

## Install

Requires Nuclear Option 0.35.4 and BepInEx 5 (Windows x64).

Close the game. Extract `HardpointInfo-Continued-v0.35.4.1.zip` from the [releases page](https://github.com/baanish/HardpointInfo-Continued/releases) and copy the `HardpointInfo-Continued` folder into `BepInEx/plugins`.

If you have the original, you can delete its `Apul.NO_HardpointInfo` folder. If you leave it in, only this one loads.

## Config

Every line can be turned on or off. Press F1 in game if you have [Configuration Manager](https://github.com/BepInEx/BepInEx.ConfigurationManager), or edit `BepInEx/config/Apul.NO_HardpointInfo.cfg`. That's the same file the original used, so your old settings carry over.

By default, a line that would read zero is hidden, except an empty value next to a loaded one.

## Build

`dotnet build -c Release -p:Game_Path="<game folder>\NuclearOption_Data\Managed"` builds the mod and copies it into `BepInEx/plugins`.

## Nuclear Option notice

This project is an unofficial community modification and is not affiliated with, sponsored by, or endorsed by Shockfront Studios Pty Ltd. Original Nuclear Option assets, vehicle designs, audio, and code are Copyright Shockfront Studios Pty Ltd 2026. All rights reserved. Nuclear Option, the Nuclear Option logo, Shockfront Studios, the Shockfront Studios logo, and all associated logos, illustrations, images, names, vehicles, aircraft, locations, weapons, characters, and the distinctive likeness thereof, are either ® or ™, and/or © Shockfront Studios Pty Ltd, variably registered around the world. Developed and published by Shockfront Studios Pty Ltd. All other trademarks, logos, and copyrights are property of their respective owners.
