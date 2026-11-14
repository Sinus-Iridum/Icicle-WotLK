# Icicle

Shows enemy spell cooldowns above their nameplates, using events visible in the combat log.

World of Warcraft 3.3.5a (Wrath of the Lich King). Based on Icicle revision `r335.01` by Thoth and Trolollolol.

[Download](https://github.com/Sinus-Iridum/Icicle-WotLK/releases/latest)

## Install

Download the installable ZIP from **Releases → Assets**. Exit WoW and copy the `Icicle` folder into `Interface/AddOns`. Open settings with `/icicle`.

## Changes in this fork

- Fixed a crash when the nameplate scanner encountered a tooltip frame.
- Recognizes native Wrath nameplates by their border and checks the name region before reading it. Aloft can still provide the name directly.
- Corrected the paths to the bundled LibDataBroker and AceHook files.

[Full changelog](Icicle/!Sinus_Iridum.txt) · [Maintainer](https://github.com/Sinus-Iridum)
