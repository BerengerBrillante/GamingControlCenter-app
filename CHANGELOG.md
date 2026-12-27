# Release notes

Versions before 0.98.60 are not listed here.

## v0.98.69
**New: equalizer** (Audio Center, Audio treatment)
- **Equalizer:** five bands with a live curve, and presets for bass, voice, speaker and night. No root needed.
- **Volume boost:** makes quiet games louder, with a limiter to avoid distortion.
- **One sound per app:** set it for all sound, for headphones, or for a single app. It also shows in Automatic Profiles.
- **AYN Thor:** the AYN equalizer is turned off while the GCC one is on, and comes back afterwards.
- Audio Center must be on. Start the game after turning the equalizer on. Sound may lag slightly.

**Held buttons and motion.**
- **Fix:** on consoles such as the AYN Thor, a button you were holding could be released by itself in emulators.
- **Console motion:** the gyro of the console now follows the orientation of the screen, so every move goes the right way.

**Privacy.**
- **Touch controller:** buttons, keys, mouse and motion are now encrypted between the phone and the console. Update GCC on both devices to benefit from it.

**Interface.**
- The interface libraries are up to date, and the Settings tiles are easier to read on small screens.

## v0.98.68
- **Fix:** the controller engine could freeze during games with a lot of rumble. It now always answers Android right away, and restarts better if it ever gets stuck.
- **Fix:** with two identical controllers on, the one outside the set could get the rumble meant for the other.
- **Switch Pro Controller:** stronger rumble that lasts as long as the game asks for.
- **Motion with an external controller:** the gyro could stay on the console instead of the controller you are holding, when the accessibility service was off or on the Odin 2. Fixed.
- **AYN Thor:** the fan could stay at a fixed speed after the screen turned off. It now always goes back to automatic.
- **Controller sets:** update an existing set in one tap. The page is also simpler, with the sets at the top.
- **Controller sets:** the set of the game you are playing now comes back if GCC restarts during the game.
- **STOP** now updates as soon as the engine has stopped, and tells you if it could not be stopped.
- **Rumble** no longer keeps going when a controller misses the stop order.
- **New default app icon.** Flat and Glass are still available in Settings.
**Privacy.**
- **App shortcuts on the touch controller:** the list of the console's apps is now encrypted between the phone and the console. Update GCC on both devices to use these shortcuts.
- **Touch controller:** fixed an unstable connection after a console used as a controller had been deleted.
- **Console to console SAVEs:** a dropped connection no longer stops receiving, GCC checks the free space first, and received files are checked more strictly.
- **Emulator saves:** GCC now keeps the last 3 backups of each emulator, and lets you choose which one to restore.
- **Safer backups:** if a folder cannot be read or a scan is interrupted, GCC now says so instead of reporting that everything is saved. A failed console to console transfer puts your previous SAVEs back.
- **DuckStation:** on consoles with both Shizuku and PService, its saves could not be backed up or restored. Fixed.
- **Smaller SAVEs folder:** only saves and save states are backed up by default. Cheats, textures and mods are now a choice for each emulator, and GCC can free the space they already take. Mario Kart 8 replays (often 200 MB) are left out; your progress is still saved.
- **Starting the service** now needs PService (AYN and Retroid consoles), Shizuku or root. The old "Run Script as root" start script is gone, for security.

**Diagnostics.**
- **New menu:** tap Users to gather a full report in one .zip file, ready to share. No computer needed.
- **Controller history:** two columns, with the live view in the top bar. It is kept when you reset GCC.
- **Reset:** now takes three separate taps, with a clear warning at each step.

## v0.98.67
**Controller sets.**
- **Settings → Players & groups:** press and hold a controller and drop it under a player, save the set, choose its apps, and GCC switches to it when one of them opens. For example Wii Remotes for Dolphin and Xbox controllers for everything else. You can also pick a set by hand.
- **Home and Back buttons:** if they do nothing on a controller, open its Map screen, tap the house icon and press them once: GCC remembers them for that controller.

## v0.98.66
**AYN Odin 2.**
- Virtual-P1, P2… now come before the built-in controller, for games that only read the first one, and the firmware no longer replaces them with its own copy.
- **Backing up changed saves** no longer misses files with spaces in their name.
- **Restoring saves** now asks first, and keeps a copy of your current saves (SAVEs-before-restore folder).
- **Tools** are now grouped in three tiles: Files Control, Thumbnails Control and ROMs Control.

## v0.98.65
**Your remaps as files.**
- **Remap files:** on the Map screen, the folder icon saves the current remapping to a readable text file (REMAPs folder), shares it, or loads one. Works per controller and per app. You choose the file name and can rename it later. Nothing changes until you press Save.
- **Retroid Pocket 5:** Virtual-P1 now comes before the built-in controller, for games that only read the first one.

## v0.98.64
**Rumble reaches your real controller.**
- **Every virtual controller can rumble:** games now see a motor on Virtual-P1, P2…, and the vibration goes to the controller you are holding (Xbox and generic controllers too, not only Switch Pro and PlayStation).
- The console itself now vibrates for the whole duration the game asks for.
- One press of Back no longer counts twice on Retroid consoles.
- **CemuDS** is now in the emulator list.
- **Player order:** Virtual-P1 now stays first in games that don't use motion, so games that read only one controller get player 1.
- GCC no longer shows "new controller" notifications for its own virtual controllers.
- **Retroid Pocket 5:** the firmware no longer replaces your virtual controller with its own copy (mixed-up buttons), and motion no longer turns itself off a few seconds after opening an emulator.

## v0.98.63
**Games only see your virtual controllers.**
- **No more extra controllers:** on rooted consoles (AYN Thor…), the real controllers in your groups disappear from the controller list games see. Games get Virtual-P1, P2… and nothing else. They come back when GCC stops.
- **AYN firmware:** it no longer takes over your Virtual-P1 or adds its own copy of an external controller.
- **Motion:** the virtual controller is now a DualSense when the console supports it, with its correct name. Its PlayStation identity is only used by apps that use motion (emulators); other games see a normal controller.
- **No empty players:** a group with no controller connected no longer creates a virtual controller.
- **Remapping:** each stick direction can be a button; the tester shows your remaps.
- **CemuDS** is recognised (profiles, saves).
- Folder shortcuts (ROMs, SD card, Documents, Download, your own), folder icon shapes, 80 % charge limit, system control tools.

## v0.98.62
**Wi-Fi controllers that just work, and console apps from your controller.**
- **Wrong code:** a controller whose console refuses its code no longer "searches" forever. After a few seconds, a window asks for the code shown on that console, saves it in the controller and reconnects.
- **Console apps on the controller:** four « + » buttons on the touchscreen controller and on "console as controller". Pick an app of the console that plays; one tap opens it there. Long press to change or remove. Wi-Fi with a code only.
- **Security:** the files the engine reads (settings, remapping, macros, touch mapping…) are signed; a file changed outside GCC is ignored.
- Screen readers (TalkBack) now name every icon-only button.
- Android 17: volume changes in the background work again; Wiimote pairing explains when Android refuses the code.

## v0.98.61
**Security and reliability.**
- If Android drops some controller events under heavy load, the buttons you are really holding and the stick positions are read again, instead of everything being released.
- Screen rotation tool (sfrotate) rebuilt for newer Android devices (16 KB memory pages).
- A library pulled in by the ad SDK had known security flaws: it is now forced to a fixed version, and the project checks every library for known flaws each week.

## v0.98.60
**Per-app remapping and a clearer Map screen.**
- **Per-app remapping:** in « Map the controls », choose « All apps » or add an app: its own remapping applies only while it is on screen. Also from Automatic Profiles: tap a controller in an app's settings.
- D-pad: all four directions can now be remapped separately (before, only one per axis), and a button can become a D-pad direction.
- Map: one box per physical button, in bold, with what it becomes below (« A → B »); tap it (or Detect, then press it) to choose. A Test button opens the tester (the controller itself, or its Virtual-P* when the service runs); back returns to Map. Save keeps you on the page, bigger buttons.
- Map: a reset button, and Wiimote / Nunchuk are named correctly and kept together by Auto sorting.
- The activity dot no longer blinks for a controller lying still (option in the Nunchuk settings of the test page).
- One « Thor Controller » card instead of two.
- Test page: the Nunchuk settings come first, tighter.
- Test page: Volume − / + are shown on built-in controllers.
- Phone controller: the screen now says to use it on a trusted Wi-Fi (presses are not encrypted).
- Logs no longer show full controller addresses.
