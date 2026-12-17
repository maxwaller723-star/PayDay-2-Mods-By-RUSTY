# PayDay 2 Mods By RUSTY

A modular collection of lightweight **SuperBLT Lua mods** for **PAYDAY 2** designed for solo runs, achievement hunting, and private co-op lobbies. Download individual mods or grab the all-in-one bundle under **Releases**.

> **⚠️ Multiplayer Warning:** These mods are built for **Solo / Offline / Private Lobbies**. Toggle them off in **Options -> Installed Mods** before joining public co-op lobbies to avoid triggering the game's multiplayer anti-cheat tag.

---

## Included Mods

### 1. Rusty's Hostage Mod (`RustysHostageMod.zip` — v1.3)
* **Infinite Cable Ties:** Tie unlimited civilians without running out of zip ties.
* **Map-Wide Shout-to-Tie:** Shout once (`F`) at any civilian to intimidate and tie every civilian on the map simultaneously.
* **Unfreeable Hostages:** Prevents SWAT and police AI from untying or rescuing tied hostages.
* **Multi-Hostage Sprint Escort:** Lead up to **12 tied hostages** at once at full sprint speed.
* **Instant Drills (`1.5s`):** Completes drills and timers in 1.5 seconds while still cleanly registering heist objectives.
* **Hostage Teleport Keybind:** Bind a key under **Options -> Mod Keybinds** to teleport all tied hostages straight to your exact coordinates.

### 2. Rusty's God Mode (`RustysGodMode.zip` — v1.0)
* **Full Invincibility:** Blocks all health and armor damage during solo Crime Sprees and testing.

### 3. Rusty's Ultimate Heist Pack (`RustysUltimateHeistPack.zip` — v1.2)
* **Infinite Downs:** Resets your bleedout counter so you never go into custody.
* **Unlimited Bag Carrying:** Carry and stack unlimited loot bags simultaneously with zero movement speed or jump penalties.
* **Host Auto-Revive:** Instantly revives downed teammates when you are hosting the lobby.
* **Instant Interactions (`0.01s`):** Grab loot bags, pick locks, and answer pagers almost instantaneously.
* **Infinite Ammo:** Bottomless magazine capacity with automatic ammo refills on every shot.

### 4. Complete 3-in-1 Bundle (`RustysCompleteModPack.zip`)
* Contains all three standalone mod folders in one download so you can toggle each mod on or off independently in-game.

---

## Installation Instructions

1. **Install SuperBLT:** Download and place `WSOCK32.dll` from [SuperBLT](https://znix.xyz) into your main `PAYDAY 2` folder (next to `payday2_win32_release.exe`).
2. **Download the Mods:** Open the **Releases** tab on the right side of this repository and download either `RustysCompleteModPack.zip` or the individual mod `.zip` files you want.
3. **Extract to `mods`:** Unzip the folder(s) directly into your `PAYDAY 2\mods\` directory:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\PAYDAY 2\mods\
   ```
4. **Configure & Launch:** Start **PAYDAY 2**, verify the mods appear under **Options -> Installed Mods**, and set your hostage teleport key under **Options -> Mod Keybinds**.

---

## Stats for Nerds (Technical Specs & Lua Hooks)

| Mod Folder | BLT Version | Target Game Hooks | Internal Overrides & Technical Behavior |
| :--- | :--- | :--- | :--- |
| **`RustysHostageMod`** | `blt_version: 2` | `lib/managers/playermanager`<br>`lib/units/civilians/logics/civilianlogicsurrender`<br>`lib/units/civilians/logics/civilianlogictravel`<br>`lib/units/props/timergui`<br>`lib/units/civilians/civilianbrain` | • Overrides `PlayerManager:remove_special` to ignore `"cable_tie"` consumption.<br>• Hooks `CivilianLogicSurrender.on_intimidated` with a recursion guard (`running = false`) to iterate `managers.enemy:all_civilians()` and trigger `on_intimidated(100, player)` + `on_tied(player)`.<br>• Sets `tweak_data.player.max_nr_following_hostages = 12` and forces `data.objective.haste = "run"` in `CivilianLogicTravel.enter`.<br>• Overrides `TimerGui:start` to `1.5s` (preventing objective softlocks caused by `<1.0s` triggers) and clears `_jamming_intervals`.<br>• Overrides `CivilianBrain:is_rescue_allowed()` to `false` and blocks `"free"` objectives.<br>• Keybind calls `unit:movement():set_position(pos)` on all tied civilians. |
| **`RustysGodMode`** | `blt_version: 2` | `lib/units/beings/player/playerdamage` | • Hooks `PlayerDamage:init` and `PlayerDamage:update` to enforce `self:set_god_mode(true)` every frame. |
| **`RustysUltimateHeistPack`** | `blt_version: 2` | `lib/units/beings/player/playerdamage`<br>`lib/managers/playermanager`<br>`lib/tweak_data/carrytweakdata`<br>`lib/network/handlers/unitnetworkhandler`<br>`lib/units/interactions/interactionext`<br>`lib/units/weapons/newraycastweaponbase` | • Resets `self._lives = self._total_lives` inside `PlayerDamage:on_downed` and `_reset_bleed_out`.<br>• Overrides `PlayerManager:can_carry` to `true` and queues extra bags in a FIFO table (`_rusty_extra_bags`), popping the next bag on `drop_carry`.<br>• Normalizes `CarryTweakData` (`move_speed_modifier = 1`, `jump_modifier = 1`, `can_run = true`, `throw_distance_multiplier = 1.5`).<br>• Hooks `UnitNetworkHandler:sync_player_movement_state` on host (`Network:is_server()`) to send `"revive_player"` when peers enter `bleed_out`, `incapacitated`, or `fatal`.<br>• Overrides `BaseInteractionExt:_get_timer` to `0.01s`.<br>• Hooks `NewRaycastWeaponBase:fire` to refill clip and total reserve ammo on every shot. |
