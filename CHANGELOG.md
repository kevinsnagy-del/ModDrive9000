# Changelog

## 1.9.0
**New in the list**
- **Post7** (beta), an unofficial killer7 expansion for POSTMORTEM. It needs killer7 installed on Steam.

**Mods by other people**
- **A second tab, Other mods.** Add a zip or a file there: database mods, changed game files and plug-ins are recognized by themselves and go into the normal game together with yours.
- **See what a mod changes** before you play, entry by entry. A mod that overlaps with another one, or is likely to crash the game, is marked. A warning never stops you.
- **Order:** every mod has a number. Where two change the same thing, the higher one counts.
- **Settings:** a mod that brings settings can be adjusted in the window, and its values go back with one button.
- **Mod lists:** save which mods are on, their order and their settings, and switch between lists.

**POSTMORTEM stays fair**
- POSTMORTEM's ranked save now reads a game database of its own, so a mod in the normal game cannot change a ranked run.
- **"Use my mods in POSTMORTEM (unranked)"** in POSTMORTEM's row gives you a second POSTMORTEM save with every mod in it. The ranked save waits beside it, untouched.
- **Make ready for ranked** looks for changed files that would keep your runs off the leaderboard and switches them off.

**Fixed**
- A button could stay pressed after a menu of ours closed.
- Two mods that change the same function of the game no longer push each other out.
- Yes / No questions no longer run out over the edges of their box.
- The list of mods has a new look.

## 1.8.11
- **The game always runs on DirectX 9 now.** DirectX 11 and Vulkan are no longer offered: neither ever got as far as the title screen in our tests. If you had picked one, you are back on DirectX 9, and the next time the mods are applied the Vulkan files are taken out again.

## 1.8.10
- Gear in the normal save is only taken for Let It Revive's when Let It Revive's own list says so. Using only its calendar no longer counts.
- Repair keeps Let It Revive's calendar file instead of writing over it.
- Restoring a backup that holds only the POSTMORTEM save says what stays as it is.
- **Several Steam accounts on one PC:** restoring a backup of the normal save only touches the account that plays. The others went back in time with it.
- Save backups: a backup that lost a file no longer counts as "nothing changed", and a PC clock that was set back no longer makes the newest backup the first one cleared away.
- An update that stops halfway keeps Start closed until the mods are applied.
- Opening an older download no longer puts an older Mod Drive 9000 over a newer one.
- When another tool was cut off while writing the game's database, its half-written change is undone before the mods go in. The database could break.
- When Let It Revive's full reset brings our rows back after an uninstall, they are taken out again. Applying the mods failed.
- "Remove completely" leaves another program's dinput8.dll alone.
- Bug reports hide the names of players from the community waiting room.

## 1.8.9
- Goes with POSTMORTEM 0.9.41-beta and Let Us Die 0.9.34-beta.
- **Works beside Let It Revive.** Its quests, gear and database changes stay when you install, update or remove mods here, and its gear stays in your normal save.
- **Let It Revive's calendar can run together with your mods:** Settings > Let It Revive, then pick your LetItRevive.exe. Its events stay out of POSTMORTEM.
- **The collab pack is a choice now:** a tick box under POSTMORTEM on the Mods page. If you have it already, it stays on.
- Before collab gear in a POSTMORTEM save becomes plain gear, because the pack is gone, a save backup is made that the game never clears.
- The chosen line on the Mods pages has one yellow frame. It looked like two frames side by side.
- The last name in the ready list of a party is no longer gray after that player said yes.
- "Remove completely" leaves Let It Revive's calendar file switched off when the game went down while loading it.

## 1.8.8
- "More info" on a mod lists everything it does.
- The question after a game update says what happens next.
- Goes with POSTMORTEM 0.9.40-beta and Let Us Die 0.9.33-beta.
- A button held while a window closes no longer counts for the next window.
- **Switching between your normal save and POSTMORTEM at the title keeps everything.** The last changes could be lost when the game had not saved them yet.
- Fixed a rare freeze and a rare crash.

## 1.8.7
- The new versions of every plug-in need this version.
- **A rare freeze at the start of the game is gone** (a window with "Pure virtual function being called", then no title screen).
- **A likely cause of another rare freeze is gone:** the picture never came up after starting the game.
- **Automatic save backups are made again.** With POSTMORTEM installed, version 1.8.6 could stop making them without saying so.
- **Works in a game folder with letters of another language** in its path.
- Mods you switched off stay off, also when another program holds the settings file at the start.
- Options changed while you play without the mods are kept when you start with them again.
- The last page of a long settings list can be left with up / down again.
- Removing POSTMORTEM can no longer leave its items in the normal game when something goes wrong on the way.
- **Your normal save is cleaned of POSTMORTEM items.** Before POSTMORTEM 0.9.35 its mushrooms could grow in the normal game. Every install or update now takes such items out of the normal save, after a backup, and so does removing the mod. Without the mod the game could close when a fighter wore one.
- **You choose what happens to your POSTMORTEM save** when you remove the mod: it stays, or it goes with its upgrades and coins.
- Your place on the leaderboard stays yours, also after "Remove completely" and a new installation.
- "Remove completely" also removes the log and freeze files.
- A slow PC no longer writes freeze reports while it is only loading.
- **A POSTMORTEM save you put back from a backup stays.** After START OVER the next start could empty it again.

## 1.8.6
- **Your saves are backed up while you play.** The game copies both saves and POSTMORTEM's progress every 20 minutes when something changed, never in the middle of a POSTMORTEM run. The Backups page lists the copies and restores them.
- **A backup holds all of POSTMORTEM now:** hub upgrades, coins, achievements and the freezer too. It used to hold only the save file.
- **A damaged or missing POSTMORTEM save repairs itself.** Its newest whole copy takes its place before the game reads it, and the waiting room says so once.
- The health check notices a damaged save, not only an empty one, and a damaged one is never restored.
- Updating one mod updates Mod Drive 9000 with it when the mod needs that. The update used to fail.
- Uninstalling puts every original file back also after an interrupted install.
- Taking out Heavenly Designs while Vulkan is on gives the renderer back to the game. It used to stay on DirectX 11.
- Bug reports keep the whole log of your last session. Old traces are shortened first.

## 1.8.5
- The new versions of every plug-in need this version.
- **Bug reports are one file.** The summary is inside the log archive, and a freeze report goes along when there is one. Your user name, Steam IDs and mail addresses are blacked out first.
- Two mods can add their own line to the same game text.
- A button filtered by two mods at once stays filtered.

## 1.8.4
- The new versions of POSTMORTEM and Let Us Die need this version.
- **Two installs at the same time can no longer get in each other's way.** The second one stops and says so.
- With Let Us Die switched off, its settings in your save are only cleared when you are really not in co-op.
- Starting the game is safer: the mods are switched on together once all of them are loaded.

## 1.8.3
- The new versions of POSTMORTEM and Let Us Die need this version.
- **Co-op and several menus work again on PCs that have not been restarted for weeks.** After about 25 days without a real restart ("Shut down" does not count), teammates could not see you and the Multiplayer button did nothing.
- **An install that is cut off repairs itself.** After a power cut, a full disk or a closed app, the next start puts the original files back and goes on.
- **"Remove Mod Drive 9000 completely" in Settings** puts the original game back and takes out every mod, the loader and the app itself. Your save backups stay.
- **Uninstalling after a game update** no longer puts old game files over the new ones.
- **Two quick double-clicks open one app,** and it cannot be closed in the middle of an install.
- **The app says what is really wrong:** an interrupted change, files changed by another mod, updates that are not in the game yet, or no internet connection.
- **One failed download no longer stops the others.**
- Pressing Enter in the bug report's contact field sends the report. It used to close it unsent, and more private data is removed from the logs.
- "Do not check for updates" really does not check, and automatic updates go in after you close the game.
- Vulkan is switched back when its download fails.
- With Let Us Die switched off after a co-op session that crashed, the game no longer keeps empty floors and dead boss buttons.
- With POSTMORTEM switched off, its entry is no longer on the title menu, where it started your normal save.
- Holding up on the D-pad marks a moment for a bug report only while you play, not in menus.
- **Reach me on Discord:** the new Discord button shows my name to copy.
- **Bug reports and feedback:** choose whether you want a reply on Discord, by e-mail or not at all.
- **The game uses less memory.** Two small leaks grew with every frame and every floor, and the mod loader's own record of the last minutes is much smaller.
- **No more huge files after a freeze.** A frozen game could leave reports of 285 MB each in the game folder.
- A rare freeze at the start of the game is gone, and menus of the mods answer again after going back to the title.
- Mod switches are remembered when the game's folder has letters like å, é or ü in its name.
- **Settings files are safe in a crash,** for every mod.
- **Messages stay inside their box.** Lines are now broken by the real width of the letters.

## 1.8.2
- The new versions of POSTMORTEM and Let Us Die need this version.
- Fixed two timers that could wait far too long once in a while.

## 1.8.1
- The new versions of DeatHUD, Heavenly Designs, POSTMORTEM and Let Us Die need this version.
- **PlayStation controllers without Steam Input work with the mods' own buttons and prompts.** The game reads a DualSense or DualShock 4 directly, and the mods only looked for an Xbox-style controller.
- **Keyboard and PlayStation controllers can answer a mod's prompt.** A prompt that hides its button from the game could miss the press.

## 1.8.0
- **Supports the LET IT DIE update of 14 December 2026** (game 5.0.8, Steam build 27277371). Mod Drive 9000 1.7.5 and older switch every mod off on this game version: update all your mods together with this version.
- Co-op ready check: once everyone is ready, the ready-check list stays on screen, all ticked, as **EVERYONE IS READY** until the floor changes (Let Us Die no longer shows a pop-up for each answer).

## 1.7.5
- Works with all your current mods. Let Us Die 0.9.23-beta needs this version.
- Two mods can now hook the same game function (Let Us Die and POSTMORTEM both need one of the game server's).

## 1.7.4
- Works with all your current mods.
- Crash reports name the code that called into nothing (a rare crash while a floor loads left no clue before).

## 1.7.3
- Works with all your current mods.
- **Quitting the game no longer leaves it running in the background.** Steam could keep showing the game as running after you quit, with no window, and Stop in Steam could not end it. (A background frame-time check could leave the game's main thread paused while it was quitting.)

## 1.7.2
- Works with all your current mods.
- The background memory check costs less per frame.

## 1.7.1
- Update all your mods together with this version.
- **No more endless freeze when a floor is missing a piece of scenery.** The game could stop on a hidden developer message box behind the fullscreen window (seen when continuing a run into one of POSTMORTEM's boss rooms); that message is now answered by itself.
- The background memory check costs less per frame.
- New calls for the plug-ins (POSTMORTEM 0.9.25-beta needs them).

## 1.7.0
- **Supports the LET IT DIE update of 1 December 2026** (game 5.0.7, Steam build 27024553). Mod Drive 9000 1.6.1 and older switch every mod off on this game version: update all your mods together with this version.
- Quitting the game no longer hangs for minutes after the window closes.
- The game no longer stutters for a moment right after it starts (a memory check now spreads its work over many frames).

## 1.6.1
- Update all your mods together with this version.
- POSTMORTEM's secret bosses are switched on in the game now (Mod Drive 9000 menu, POSTMORTEM's page), not on this app's Mods page.

## 1.6.0
- Update all your mods together with this version.
- A mod's packages are smaller where they are built on your PC (POSTMORTEM's new props).
- If the game's own server ends the game, the log now says why, so a bug report shows the reason.
- With Debug -> Probes / logs on, short freezes (a frame stuck 150 ms to 1 s) are noted in nativehook-hitch-stacks.txt with where the game was, so a stutter report says what caused it.
- Heavenly Designs' **Texture filtering** setting is applied from the very start of the game (the game reads its texture settings before any plug-in loads).
- **Renderer setting:** it shows Vulkan only when DXVK's files are really in place. If the first download failed, picking Vulkan again now tries again (it used to show Vulkan while the game ran DirectX 11).

## 1.5.1
- Update all your mods together with this version.
- Map markers for teammates no longer jump to the middle of the map while a teammate is in a cutscene or loading.
- The background memory check now runs on every floor and when the game closes. It used to check only the first floor.

## 1.5.0
- Update all your mods together with this version (Heavenly 1.4.0 needs it).
- **Choose the renderer:** Settings -> Renderer picks DirectX 9 (what the game has always used) or DirectX 11, from the next game start. DirectX 11 ships with the game but was never switched on. It keeps compiled shaders between sessions, so there are fewer short freezes the first time an effect appears.
- With Heavenly Designs installed, **Vulkan (DXVK)** is a third choice. Its three files are downloaded from DXVK's own release and placed next to the game. Picking another renderer or uninstalling removes them again, and any file of the same name that was there before is put back.
- Co-op position updates are sent 20 times a second at any frame rate. With vsync off they used to follow the frame rate.
- Graphics settings written as a group of values are now replaced whole.
- **A crash no longer looks like a hang.** The game's own crash reporter tried to reach a network share that does not exist and waited a minute or more for it; it now gives up at once. A crash while the game is already closing ends the game quietly instead.
- A background memory check runs in the first three sessions of a new version and writes anything it finds to the log, to track down that crash on closing.
- Plug-ins can read a button the game is told to ignore (needed by Let Us Die's escalator and POSTMORTEM's prayers).

## 1.4.9
- Update all your mods together with this version (DeatHUD 1.1.12, Heavenly 1.3.8, POSTMORTEM 0.9.19-beta and Let Us Die 0.9.15-beta need it).
- Mods now always see the CURRENT floor after an elevator or escalator ride. The previous floor stays in memory for a while, and mods could read it by mistake.
- The co-op ready check list is drawn with the game's own menu art.
- Checks its own engine offsets at start-up and says so in the log if a game update moved them.

## 1.4.8
- Update all your mods together with this version (Let Us Die 0.9.14-beta and POSTMORTEM 0.9.18-beta need it).
- Mods can hook twice as many game functions (the new co-op and POSTMORTEM versions use more than the old limit allowed).
- Safer floor settlement: a deposit the game cannot find stays an error instead of being skipped, which could have written a missing item into your storage.

## 1.4.7
- The mark key for bug reports is **End** (or hold **D-pad up** for a second). Insert no longer marks: the game's menus use it for the Y button.
- Update all your mods together with this version.

## 1.4.6
- **Mark a moment for a bug report:** press **Insert** or **End**, or hold **D-pad up** for a second (a tap is still the co-op ping). The moment is written to the log with what the game did just before, and the bug report lists every mark first.
- Bug reports also list the co-op problem lines (with Let Us Die), and both are kept when the Logs switch is set to errors only.
- Fixed a crash when the game settles a floor it has already forgotten (seen when leaving a floor by elevator in co-op).
- New plug-in functions for Let Us Die 0.9.12-beta.

## 1.4.5
- **Bug reports send every log in one file:** a logs.tar.gz with the mods' logs, the game's log, the freeze and crash reports, and Mod Drive's own install and app logs (Windows opens it like a folder).

## 1.4.4
- **For the LET IT DIE update of November 2026 (game 5.0.6).** This is the first release that works with it: every download was moved to the new game build. Update all of your mods together.
- Plug ins are switched on more safely while the game runs: a new hook goes live on the next frame, written while the game's other threads are paused, so a hook can no longer catch the game halfway.
- A plug in can no longer call into the game from the wrong thread: such a call is refused and written to the log instead of risking a crash.
- Log lines written at the same moment by two threads no longer overwrite each other.
- The crash logger now records crashes it used to ignore in a few places.
- Lighter: the crash flight recorder does a third of the work per game call, and cached object lists refresh a little at a time instead of in one 10 ms step (no more small stutters every half minute).
- Needed by Heavenly Designs 1.3.4 and Let Us Die 0.9.9-beta.

## 1.4.3
- **After a LET IT DIE update:** Mod Drive 9000 can put back the original game files that the update did not replace. Steam only replaces the files its update changes, and an old modded file left behind could stop the updated game from starting. When the app says LET IT DIE was updated, choose **Put the original files back** to play unmodded until a Mod Drive update for the new game version is out. Your saves are backed up first.
- The plug-ins are unchanged: keep DeatHUD 1.1.7, Heavenly Designs 1.3.3, POSTMORTEM 0.9.13-beta and Let Us Die 0.9.8-beta.

## 1.4.2
- Bug reports now carry your whole session logs (compressed), plus the record of where the game was during a freeze. A long session used to arrive with only its last part, which could cut off the problem itself.
- Fixed: start-up messages no longer take the bug report's problem snapshots, so the snapshots show what went wrong later.
- Party panel: a teammate's rage number shows again, including 0.
- Performance report: the "our work" total no longer counts sub-steps twice, and co-op's network work is broken down by part.
- Update Let Us Die to 0.9.8-beta, POSTMORTEM to 0.9.13-beta, DeatHUD to 1.1.7 and Heavenly Designs to 1.3.3 together with this version.

## 1.4.1
- The Mods tab draws its lists as wide rows across the screen, so plug-in settings show their whole name and value (they were cut short). `ModDrive/moddrive.ini` `[listpage]` `wide=0` brings the old list back.
- Party panel: a long name or "(away)" no longer runs out of the panel, the rage number is centred and larger, and the player colours are green, cyan, purple and light grey (no more red-looking plate).
- Performance: plug-ins look game functions up much faster, and periodic full searches of the game's object table were cut down (they caused small hitches every few seconds).
- Fixed: a co-op floor record with non-English text could be cut in the middle of a character, which crashed every member who joined.
- Plug-in API: LidHudScalePush / LidHudScalePop (scale a game drawing), LidLevelGen / LidLevelAgeMs (when the level last changed), party panel preview and position for Let Us Die.
- Update Postmortem to 0.9.12-beta, Let Us Die to 0.9.7-beta, DeatHUD to 1.1.6 and Heavenly Designs to 1.3.2 together with this version.

## 1.4.0
- Plug-in API: LidHudTile / LidHudTileEx -- a plug-in can draw any game texture on the HUD, whole or a part of it, with a blend mode (Postmortem 0.9.11-beta needs it for its title logo).
- Update Postmortem to 0.9.11-beta and Let Us Die to 0.9.6-beta together with this version.

## 1.3.9
- Installing, updating and removing mods is much faster. The step that applies the script edits to the game took 2 to 8 minutes, depending on the mods you have; it now takes about a minute. The game files it produces are exactly the same as before, so nothing needs to be re-applied.

## 1.3.8
- Plug-in API: LidAddScriptResultCall -- a plug-in can read and change the answer a game script function gives to its script caller (Heavenly Designs 1.3.0 needs it: bare-fist guard, stealth finisher).
- Freeze notes (nativehook-hitch-stacks.txt) now also record the video memory in use against its budget, the free RAM, and where the graphics threads were standing.
- Update Heavenly Designs to 1.3.0 together with this version (it does not load on an older Mod Drive 9000).

## 1.3.7
- Fixed: the host could hold only 16 function hooks and the mods ask for 24, so the last ones were refused at every start. In POSTMORTEM that had switched off the run-start mushroom clearing, boss rush's fresh floors, the bank and tank caps, the achievement descriptions and reward texts, and the daily box / Reward Box filters. The host now holds 64 (and more frame ticks, overrides and code patches).
- Update Postmortem to 0.9.9-beta together with this version.

## 1.3.6
- Plug-in API: LidHudAnchorRect and LidHudWorldRect -- a filled box at an offset from a point of the screen or of the world (used by Heavenly Designs' posture bars).
- When the game freezes for more than a second, where it was stuck is noted in nativehook-hitch-stacks.txt (helps find the cause of lag spikes).
- Faster lookups of game objects by name (a 45 to 100 ms hitch each, several at the first floor of a session).
- A list screen opened during a scripted scene no longer returns the fighter to normal play when it closes (the scene does that).
- The name index no longer rebuilds itself in the middle of the hub load.
- Fixed a stall of about one second on the first floor of every session, and many shorter ones in a session's first minutes: looking a game name up no longer walks the whole name table.
- Fixed: the host could hold only 64 function overrides, and the mods together had reached that number. Later ones were refused silently.
- Fewer small hitches during play: the game's manager objects are looked up once per map instead of every 10 seconds.
- The hitch notes (nativehook-hitch-stacks.txt) also name the two busiest other threads during a freeze (the rendering thread, a loader), with their CPU time.

## 1.3.5
- Fewer stutters when a floor starts: plug-ins looking up a game function for the first time no longer search the whole game (each lookup used to freeze a frame for about 40 ms, and a new floor made dozens of them).

## 1.3.4
- **Update setting** (next to Check for updates): *tell me* (as before), *install automatically* (updates and applies them when Mod Drive 9000 opens), or *do not check* (only the button checks).
- **Select all** and **Remove selected**: tick several mods and remove them in one go (your saves are backed up first and are not deleted).
- Clicking a mod's row now selects it. The mod's page (features and changelog) opens from its new **More info** button.
- Faster object lookups for every plug-in (lookups for things that are not there, and lookups by exact name, are cached).

## 1.3.3
- After an update, the mod shows "Updated" straight away instead of "Update ready" for a few seconds; the list stays on screen while Mod Drive checks GitHub again.
- Fixed: the game's Mod Drive 9000 tab said Quick Start was not installed when it was (and the log warned about it every start).
- Less noise in the game's log (a menu check no longer reports a "problem" on every pause menu).
- Fixed: plug-in pop-up messages were never shown in POSTMORTEM (a filter for the game's old raid notices hid them too).
- Fixed: text in the game's own font (used by plug-ins) could go missing for a while after a map change or on returning to the hub. Mod Drive now keeps the font, so the text always shows in the game's font.
- Fixed a memory leak: text the game handed back to plug-ins was never freed. In long sessions it added up.
- Slow-down reports in the log now name the plug-in function responsible, not Mod Drive's own lookup code.

## 1.3.2
- **Progress bar:** applying, adding and updating mods show a percentage and the time taken; other actions show a moving bar.
- "Reading your game folder" counts the seconds, so you can see it is working (the first time can take a minute).
- **Mod Drive 9000 keeps its own log** (`app.log`, in the Logs tab): each start, which window it opened, anything that failed or was slow, and errors in the window itself. Reports from the app include it.
- The version in the header is Mod Drive 9000's own again (it showed the installer's).

## 1.3.1
- **Mod Drive 9000 opens in its own window on every PC.** It used to need Microsoft Edge in its usual place, and opened as a browser tab without it. The window is now Mod Drive 9000's own (built on Microsoft WebView2, part of Windows 10 and 11), with its icon in the taskbar.
- Updates replace the window program even while it is open.

## 1.3.0
- **Install from anywhere:** unzip the download anywhere (Downloads is fine) and open `ModDriveInstaller\ModDrive9000.exe`. It finds LET IT DIE through Steam, installs itself into the game folder (every file checked) and opens from there.
- **Get more mods:** the app lists the plug-ins you do not have yet (DeatHUD, Heavenly Designs, POSTMORTEM, Let Us Die). Tick them and choose Add selected: each is downloaded from its GitHub page, checked against its SHA-256 and applied to the game in one go. No more unzipping plug-ins by hand.

## 1.2.0
- The installer can download content from its original authors (checked file by file against the original) and refuses to install a mod without content it needs -- POSTMORTEM 0.9.4-beta uses this for its collab content.
- Older Mod Drive versions skip mods that need this one instead of installing them half-way.
- (2026-11-06 refresh of the 1.2.0 download) `ModDriveInstaller\THIRD-PARTY-NOTICES.txt` and the `licenses` folder: the licences of Node.js, UELib, the .NET runtime and lzo1x, which ship in this download. `ModDrive9000.exe` now carries full version information and a Windows manifest. Nothing else changed.

## 1.1.0
- Supports the LET IT DIE update of 2026-10-20 (Steam build 25923506).
- **The Mod Drive 9000 app** (`ModDriveInstaller\ModDrive9000.exe`): one window for your mods, updates (tick the ones you want), applying them to the game, the health check and repair, and save backups. The .bat files moved to `ModDriveInstaller\cmd`.
- After a game update, the game now asks "Do you want to quit the game and open Mod Drive 9000?" and the app continues once the game has closed.
- POSTMORTEM and other plug-in notices work without Let Us Die installed.
- "Open Mod Drive 9000" from inside the game, and a desktop shortcut.

## 1.0.0 (first public release)
- The Mod Drive 9000 tab in the options screen: plug-in list, details (X), on/off (Y).
- Plug-in host with a stable plug-in API.
- Installer:
  - applies packs to your own game files (no game files distributed);
  - SQL, bytecode, package, ini and generated-package support;
  - patches the exe's hash checks.
- **Backups:**
  - the original game files, backed up once;
  - your saves (normal and POSTMORTEM), backed up automatically before every change, newest 10 kept;
  - restore all saves or just one of them.
- **Integrity scanner** (`Verify.bat`) and **repair** (`Repair.bat`).
- **Updater** (`Update.bat`) for Mod Drive 9000 itself and every plug-in, from GitHub releases. Downloads are checked against their SHA-256 digests.
- **Game-update guard:** an unknown game version switches Mod Drive off instead of hooking the wrong code.
- Quick Start pack: skips the splash screens, the title movies and the press-any-key screen, and removes the title's fixed waits when a game starts.
