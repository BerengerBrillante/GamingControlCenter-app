# Gaming Control Center

**Turn your Android handheld into a proper console.**

Controllers, saves, sound, fan, profiles and many useful tools in one place.

[**Early access on Patreon**](https://www.patreon.com/BerengerBrillante) · [**Videos**](https://www.youtube.com/playlist?list=PLAsJJg_rvdMI) · [**Discord**](https://discord.gg/Nanxvf95Aq) · [**Release notes**](CHANGELOG.md)

![Main menu](images/home.png)

I play on an AYN Thor, an Odin 2 and a Retroid Pocket 5, and I was tired of fighting with controllers, settings and save folders every time I wanted to start a game with my friends. So I made the app I was missing.

> **Status: beta, in early access.** The interface will change, features will be added, bugs will appear. But it works!

---

## What I use it for every day

| | | |
|---|---|---|
| **Controllers** | Press a button and the controller joins a player. Emulators always see Virtual-P1, Virtual-P2 and so on, whatever order you connect them in. If a battery dies in the middle of a game, a free controller can take over. | [Video](https://youtu.be/yu50v69YJ7I) |
| **Several controllers, one player** | Merge the console's own controller with an external one, or two Joy-Cons into one. | [Video](https://youtu.be/0jYIyaVYPP8) |
| **Motion** | Every player can use motion at the same time, and each controller keeps its own. | [Video](https://youtu.be/1Szj2B-6F1A) |
| **Wiimotes** | Pair them straight to your console, with Nunchuk, motion and rumble. | [Video](https://youtu.be/-glH_0rdi5A) |
| **Profiles** | Launch a game and its CPU, fan, volume, sound and button mapping are applied. | [Video](https://youtu.be/8BxqJmXrBlI) |
| **CPU and fan** | Pick the generation you are playing: quiet for retro, full power for recent games. | [Video](https://youtu.be/urzp2zZbvfM) |
| **Saves** | Back up the saves of more than 45 emulators into one folder, then restore them. | [Video](https://youtu.be/3D7h3lESHVc) |
| **Touch games** | Play touchscreen games with a controller, with a layout saved for each game. | [Video](https://youtu.be/gethaXo8Al4) |
| **Sound** | One volume fader per app, an equalizer, and sound profiles you recall in one tap. | [Video](https://youtu.be/CbUx7pAaOnI) |
| **LEDs** | Four RGB zones, and a charge LED that finally makes sense. | [Video](https://youtu.be/r8HTM1lGSXE) |
| **Shortcuts** | Rename your games' home screen shortcuts and choose their icons. | [Video](https://youtu.be/aNEMy0rRBgM) |

---

## Screenshots

| Players | Controller sets |
|---|---|
| ![Several controllers for one player](images/players.png) | ![Drag controllers under players and save the set](images/controller-sets.png) |
| **Automatic profiles** | **CPU and fan** |
| ![Settings applied when a game opens](images/automatic-profiles.png) | ![Profiles by console generation and fan modes](images/cpu-and-fan.png) |
| **Equalizer** | **Sound profiles** |
| ![Five band equalizer with a live curve](images/equalizer.png) | ![Ready-made sound presets](images/sound-profiles.png) |
| **Saves** | **Screen mapping** |
| ![Back up and restore](images/saves.png) | ![Touch controls mapped to a controller](images/screen-mapping.png) |
| **LEDs** | **Phone or console as a controller** |
| ![RGB zones and effects](images/leds.png) | ![Create a touch controller](images/phone-controller.png) |

You do not have to leave your game to change a setting. Pull down the quick settings and the tiles are there.

![Quick settings tiles](images/quick-tiles.png)

---

## All the features

<details>
<summary><b>Controllers</b></summary>

* Automatic detection of built-in, Bluetooth, USB and 2.4 GHz controllers, and of the Microsoft Xbox receiver
* Virtual controllers (Virtual-P1, P2...) that merge several physical controllers into one player
* When a real controller disconnects then comes back, it gets its player slot back
* Controller sets: drag controllers under players, save the set, and GCC switches to it when a chosen app opens
* Real controllers are hidden from games once virtualized, to avoid duplicates
* Rumble sent to the controllers in use
* Custom names and colours, controller history

</details>

<details>
<summary><b>Mapping</b></summary>

* Button remapping per controller and per app, including D-pad and stick directions
* Remaps saved as files you can share and load
* Home and Back button learning
* Turbo and recorded macros, with the M1 and M2 buttons
* Keyboard and mouse as a controller, or controller buttons as keyboard keys
* Screen Mapping: touch controls mapped to a controller, for games without controller support
* Stick dead zone, stick sensitivity and button debounce

</details>

<details>
<summary><b>Motion</b></summary>

* Gyro and accelerometer passed to the virtual controller, for compatible emulators
* Console gyro usable on Virtual-P1
* Axis and centre settings for each source, with a 3D view

</details>

<details>
<summary><b>Wii and Switch controllers</b></summary>

* Wiimote and Wii U Pro Controller pairing, permanent with the red SYNC button
* Nunchuk, Wiimote rumble and motion
* A left and a right Joy-Con act as a single standard controller
* Dolphin-gcc comes ready to use: pointer on the right stick, touch pointer and gyro, all at once, without the pointer drifting ([video](https://youtu.be/cmq1UGqM0U0))
* Pointer calibration

</details>

<details>
<summary><b>Phone or console as a controller</b></summary>

* Phone as a touch controller or touchpad, over Wi-Fi or Bluetooth, up to 4 over Wi-Fi
* Another console as a controller
* Rumble and motion from the phone
* Shortcuts to open the console's apps from the controller
* Pairing code, with a signed and encrypted connection

</details>

<details>
<summary><b>Hotkeys</b></summary>

* Button combos that work during games
* Volume, brightness, app switching, frontend, quick menu and settings
* Open any app with your own combo
* Ready-made hotkey model, and your own hotkeys
* Back + D-pad moves an app between screens

</details>

<details>
<summary><b>App profiles</b></summary>

* Settings applied automatically when an app opens: controller style, triggers, remapping, motion, sound, display, performance and fan
* A scan that finds games, emulators and streaming apps

</details>

<details>
<summary><b>Saves</b></summary>

* Backup and restore of emulator saves in one folder
* The last 3 backups are kept for each emulator, and you choose which one to restore
* Your current saves are copied before a restore
* Encrypted save transfer between consoles, with a 6-digit code
* Backup and restore of GCC's own settings
* BIOS folder with a file check, and sync from your own GitHub repository if you have one

</details>

<details>
<summary><b>Audio Center</b></summary>

* A volume fader for each app, grouped into racks with master faders
* Equalizer with five bands and presets, and a volume boost with a limiter
* One sound for everything, for headphones, or for a single app
* Sound profiles and presets
* Left and right balance, and mono
* Volume limit for children, separate for speaker and headphones

</details>

<details>
<summary><b>Performance and power</b></summary>

* CPU and GPU underclocking, with live graphs
* Profiles by console generation, applied automatically to known emulators
* Fan modes and custom fan curve
* RAM monitoring and cleaning, manual or automatic
* GPU driver recommendations and links to the download pages
* Battery information, 80 % charge limit and charging separation

</details>

<details>
<summary><b>Screens</b></summary>

* Profiles for handheld, dual portable screen and docked mode
* Automatic rotation, and desktop mode in one click without a reboot
* Docked mode with brightness, extra dim and off protection for the first screen
* Colour saturation for the internal screen, an external screen and the Retroid Dual Screen
* Launch an app on a chosen screen

</details>

<details>
<summary><b>LEDs</b></summary>

* Solid, Breathing, Rainbow, Wave, Reactive, Battery, SNES and app icon colour modes
* Separate zones, intensity and speed
* Charge LED control

</details>

<details>
<summary><b>Tools</b></summary>

* Files: recent files, hidden folders, folder shortcuts
* Apps: App Freezer, Animation Speed, App Rescuer
* Shortcuts: pin games to the home screen, rename shortcuts and change their icons
* ROMs: ZIP compressor, IPS, UPS and BPS patcher, CHD converter, RVZ converter, multi-disc playlists (based on [Mimir](https://github.com/ItsRetroPup/Mimir))

</details>

<details>
<summary><b>Interface and system</b></summary>

* English, French and Spanish, with more to come
* Four theme families, with colour variants and day, night or automatic mode
* On-screen keyboard you can use with a controller
* Quick settings tiles
* Start at boot, with the apps of your choice
* Built-in user guide ([video](https://youtu.be/Vsm5_98gL8E))
* Controller tester and a one-tap diagnostic report ([video](https://youtu.be/0_wZUzGscso))

</details>

### Coming next

* Retroid Pocket Nova and Pocket Duo, then basic Anbernic support
* PS Vita and PS4 shortcuts
* More languages
* Custom patches and tweaks for the adapted emulators

---

## Requirements

| | |
|---|---|
| **Android** | 8.0 for basic functions | Android 13 for proper advanced functions.
| **System access** | PService (already on AYN and Retroid consoles), or [Shizuku](https://shizuku.rikka.app/), or root |
| **Tested on** | AYN Thor, AYN Odin 2, Retroid Pocket 5 |

Other devices from the same brands should work, but fan, LEDs and CPU settings depend on the hardware available. Some features need PService, Shizuku or root.

## Install

1. On an AYN or Retroid console, go straight to step 3: PService is already there.
2. On any other device, install and start [Shizuku](https://shizuku.rikka.app/), then grant Gaming Control Center its permission. Not needed with root.
3. Turn on the accessibility service when the app asks for it. It is needed for app volumes and profiles. GCC reads only the name of the app in front, never what is on screen or what you type.
4. Tap **START**.

---

## Emulators adapted to Gaming Control Center

I adapted open source emulators so that each virtual controller goes to the right player ([video](https://youtu.be/AAdPOZ28ZRU)). They are free and open source for everyone.

* **CemuDS-gcc** (Wii U). The GamePad goes to the second screen, or to another Android device running CemuDS-gcc. With 2, 3 or 4 players in split screen, each one can play full screen on their own device. [Download](https://github.com/BerengerBrillante/CemuDS-gcc/releases/latest)
* **Dolphin-gcc** (GameCube and Wii). Motion, pointer and touch work together with the virtual controllers. [Download](https://github.com/BerengerBrillante/dolphin-GCC/releases/latest)
* **Eden-gcc**. Source code only. [Project page](https://git.eden-emu.dev/BerengerBrillante/eden-gcc)

These are forks, so please report problems to me and not to the original teams. No games or system files are included, please use your own copies.

---

## Is it safe?

This page does not contain the source code: Gaming Control Center is not open source. Here is what you can check.

* **No account.** GCC does not ask you to create one.
* **Reports never leave without you.** The diagnostic report is a file that you choose to send. It never includes your pairing code, your app profiles or the app you have open.
* **Check your file.** Every official APK is signed with the same key. Its SHA-256 certificate fingerprint is:

```
4bd34eb5a1b44fd8cfe985f1e961c28d033c8b560292f9259c4bc9fb07a9c21a
```

If your file shows another fingerprint, it does not come from me. You can check it with `apksigner verify --print-certs file.apk`.

---

## A question, a bug, a feature you would like?

Come and talk to me on [Discord](https://discord.gg/Nanxvf95Aq). If something does not work on your device, open **Diagnostics**, tap **Users** and send me the .zip file it creates.

Tell me which console you play on and what annoys you most about it. That is how I choose what to work on next.

## Built with

Kotlin, Jetpack Compose, Room, Shizuku, and a native C service talking to `/dev/input` and `uinput`. The virtual gamepads are real kernel devices, not an emulation layer: games see them as ordinary controllers.

## Credits

Designed and directed by **[Bérenger Brillante](https://www.berengerbrillante.com)**, with code written with Claude.

Controller database seeded from [RetroArch's joypad autoconfig](https://github.com/libretro/retroarch-joypad-autoconfig). Emulator catalogue seeded from [RJNY's Obtainium Emulation Pack](https://github.com/RJNY/Obtainium-Emulation-Pack). The licenses of third-party components are included in the app.

## License

Copyright (c) 2026 Bérenger Brillante. All rights reserved. Gaming Control Center is **not** open source: no permission is granted to copy, modify, distribute or use this software or its source code, in whole or in part, without the prior written consent of the author. Third-party components remain under their own licenses.
