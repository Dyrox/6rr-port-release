## v1.0.4 (2026-12-19)

**Ghost Battle**
- "YOUR LEVEL" is back. On the level select it now marks your car's real level, which goes by horsepower class (Level 8 = 815 HP, Level 10 = 840 HP). Before, cars with a high class rank had no "YOUR LEVEL" at all.
- The opponent list shows "YOUR LEVEL" again over ghosts at your level. In 1.0.2 it was almost never shown.
- Your car's ghost level is now saved by horsepower too, so searching by level finds opponents at the right level. Cars on the server are updated the next time they are saved.

## v1.0.3 (2026-12-19)

**LAN Versus (same network, no server)**

LAN Versus doesn't use rooms. Rooms are only for Online Versus, and while you are in a room your LAN settings are not used. To play on your own network:
1. On every PC: Settings → SYSTEM → LAN Versus On. Give each PC a different Machine Number (0, 1, …) and the same Group.
2. Under Other PCs' Addresses, type the other PCs' addresses. "This PC's Address" shows yours. This is needed on most home Wi-Fi, and on any PC with Radmin VPN, Hamachi, ZeroTier, Tailscale or WSL / Hyper-V installed.
3. Restart the game. "Link Now" should say it hears the other PC.
4. One player accepts challenges after the car data (press right to Accept VS, then gas). The other touches their card and answers YES (press right, then gas).

Fixes:
- An old `relay =` / `room =` line in wmport.ini (from the website rooms before 1.0) no longer blocks LAN Versus. The game falls back to your LAN settings and logs a line telling you to delete the old lines.
- Windows: an address in the list for a PC that isn't running the game no longer slows down receiving from the others.
- macOS: the app now explains why it asks for Local Network access. Allow it, or LAN Versus can't reach the other PCs. After an update, check System Settings → Privacy & Security → Local Network again.

## v1.0.2 (2026-12-16)

More fixes for what you reported. Thanks!

**Crowns and ghosts**
- Another player's crown car is no longer labelled as your own ghost. Your own ghosts are marked as yours; other players' crown cars are marked as rivals, as on the cabinet
- The stamp screen after a ghost battle shows the challenger's real car logo instead of always the Corvette ZR1
- If uploading a crown ghost fails on a slow connection, the game now tries again (up to 3 times), so a new crown keeps its own ghost run

**Terminal**
- The terminal plays its own music (TER_01B) and goes back to the menu music when you leave
- Window sticker and name keyboards: only one page button (カナ / ＡＢＣ / …) lights up at a time, and the keys follow it

## v1.0.1 (2026-12-15)

Fixes for what you reported after 1.0. Thanks!

**Online Versus**
- The attract screen and the title now show the linked cabinets ("4 cars in linked play", "1P to 4P play available") instead of always "1P play available"
- With 4 players, two cars no longer share one grid slot when the 3rd and 4th player join a little late
- To start a versus in a room: one player plays with challengers accepted (choose Accept), the others touch their card and answer YES to the challenge. Both screens start on Refuse / NO, as on the cabinet

**Terminal dress-up**
- The wing page has the cabinet's third button again, "Original shape": put the car's stock wing back on (also from a GT wing). "No mods" removes the wing
- Part pictures no longer turn into blank orange squares when you open the terminal a second time

## v1.0.0 (2026-12-15)

**wmport 1.0: the biggest update so far.** The arcade's terminal, the Online Versus lobby and mods are now in the game, and every port screen has a new look.

**The terminal is in the game.** The arcade's terminal, rebuilt: pick TERMINAL on the mode select.
- My Garage: car data, the settings editors, dress-up with the 3D turntable, name plates, photo mode
- Items: accept items and car tickets (a ticket becomes a new car), plus the scratch card
- Events: OCM rankings, the hall of fame, Koshien, the news line
- Works online and offline. The website's offline terminal is gone.

**Online Versus lobby in the game.** Make or join rooms from the pause menu or the launcher, by list or room code. Games now also try a direct connection next to the relay, for lower lag.

**Mods.**
- Replace files with plain PNG / WAV / OGG, data patches, Lua 5.4 scripts
- A Mods page with per-mod settings
- Modder tools (`--mod-tool`, Ctrl+F9 file finder) and five example mods; guide in `modding/guide/`
- Gameplay mods: results are not uploaded, and Online Versus only with players who have the same mods (the launcher says so)

**A new look** for the launcher, settings, pause menu, key / controller / wheel pages, the lobby and the Mods page.

**Easier to play**
- Hold a direction to keep moving through lists
- Esc / B goes back wherever there is a back; elsewhere it opens the pause menu
- Hold Enter / A to fast-forward the screens after a race
- Terminal dress-up: Q/E turn, R/F tilt, Tab or LB/RB tabs, Z/X or LT/RT pages, 1–5 categories, right stick and mouse drag turn the car; a new focus ring
- Launcher: it's clearer what Enter will do

**Fixes**
- Story mode's 2nd round onwards now uses the arcade's harder rivals and traffic (it always played as round 1)
- The camera stays at the finish line after the goal, as on the cabinet
- Night water reflections in replays
- Mode select: SETTINGS / TERMINAL no longer animate TIME ATTACK
- Sharper Chinese text at high resolutions
- Story rivals' wheels, the time zone strip after RANDOM, the pause menu's closing press no longer reaches the screen below, and more

## v0.2.37 (2026-12-10)

- feat(port): the "Ride with Kitami" panel under the meter in the story episodes he rides along (4, 5, 9, 10, 30), red while he talks

## v0.2.36 (2026-12-10)

- fix(port): the neon is pulled 20 cm towards the eye (was 6 cm): on Fukuoka's concrete slabs the plane sits a few cm under the drawn road

## v0.2.35 (2026-12-10)

- fix(port): the neon is no longer cut by raised road pieces (pulled 6 cm towards the eye along the rays, WM_NEON_PULL); story rivals keep their own rims in cut-scenes (WM_RIM_SHARE defaults to off)

## v0.2.34 (2026-12-09)

- feat(port): offline ghost battles list the game's default ghosts; the list's level is the ghost level

## v0.2.33 (2026-12-09)

- feat(port): a "this software is 100% free" splash at every start, and the line on the launcher
- fix(port): ghost battle Recommend searches a random run area, as the exe does

## v0.2.32 (2026-12-09)

- fix(server,port): Bingo by the day; a card with its 3 lines is done until the next day
- fix(port): versus without the catch-up boost when every player holds the brake on the time zone screen (真剣勝負)
- fix(port): the exe's dress-up points for crown, appointment, event-final and expedition races
- feat(port): log "wmport: quitting" when the normal exit begins
- fix(server,port): a crown picked and left can be picked again at once
- fix(port): Linux exits cleanly when the display server closes the window

## v0.2.31 (2026-12-09)

- feat(port): draw the custom name plate in the race HUD and the custom frame in the VS intros

## v0.2.30 (2026-12-09)

- fix(port): keep the name plate, terminal background and custom frame instead of sending 0

## v0.2.29 (2026-12-09)

- fix(port): ghost battles show the race's course: the rival list's COURSE panel follows the cursor's ghost (SetBGParam parts_select00; it said C1 Area over Hiroshima ghosts), B021_2 has the ghost race's branch (mode 1, the run area's flash course, the start ramp's texts; it showed the story's Yokohama episode); offline the free search's area with no card ghost races the DLL's target from that area (it raced the card's first ghost, wherever it ran)
- fix(port): the car select's background picture has all five cars (it took four: the fifth car's large preview was empty)

## v0.2.28 (2026-12-08)

- feat(port): story cut-scenes shake the camera on CAM_SHAKE and step their effects at the SLOW speed
- fix(port): a controller's shift buttons in the story's B FrontEvent move the lever the B half starts with (as the keyboard's do); the ghost's race log line shows its GT wing
- fix(port): GT wings and Koshien / championship / opponent / challenger ghosts' dress-up go through the server: Car.gt_wing (15) written and read as the exe does (sub_1406EA620 case 12 / sub_1406E5010: pillar = 2 (height - 1) + side, colour = 2 main_wing_color + material) with wing 0xFFFFFFFF (it went out as 0, the aero kit's wing); the website's GTWing mapping (a guess) is the game's, end plates 1..4; the default GT wing is the exe's (OUT, M, F1, E1, colour 14); a wing takes the GT wing off

## v0.2.27 (2026-12-08)

- fix(port): ghosts are drawn as their own cars: the search reads the ghost Car's dress-up (custom colour, neon, wing, wheel and colour, aero, bonnet, mirror, trunk, plate frame), B071_8 shows it (it showed the player's own parts on the ghost's model) and the race loads it in the ghost's slot (it drew the model stock)
- feat(port): Engine and Car Effects volume sliders on the settings' AUDIO page ([sound] engine / car_se, live): every car's engine voices, and the player car's tyres, brakes, wall, crashes, valve, backfire and RX7_REV; 100 % = the exe's mix, byte-identical; menu_controls_check audio_levels

## v0.2.26 (2026-12-08)

- fix(port): event_scene.cpp includes <cmath> (std::floor; the Linux GCC build of v0.2.25 failed)

## v0.2.25 (2026-12-08)

- fix(port): story cut-scenes under a SLOW seed draw the scene's fractional frame as the exe does (sub_1401F4020: body and wheel rotations slerped, translations lerped, the roll angle and rim speed rules; the shot of int(frame) at its fractional progress, no blend across a cut) and step every seed each game frame with the float frame, instead of repeating whole frames
- fix(port): a manual car's story B half starts in the gear the A half was suspended in, not 2nd: the lever is carried over the hand-over and its FrontEvent (the exe's lever is the cabinet's, read every frame, never reset)
- test(port): the test autopilot's shift=0 leaves a manual car's lever to the driver; headless --flow-input gear1..gear6 in a race put the lever in, as the keyboard's gear keys

## v0.2.24 (2026-12-08)

- fix(port): the ghost list's car icons (B071_3_3) are drawn at the aspect the exe gives them, 1.0 for the 400 x 400 picture (the setup's +52, CarRenderingTexture +40), not the default 1360 / 768: every car was squeezed to 56 % of its width

## v0.2.23 (2026-12-08)

- test(port): WM_PREMAKE_BUDGET sets the race preload's per-frame GPU budget (a tiny one makes the windowed hand-over wait: 301 frames on Tokyo TA, pictures at 17 ms meanwhile)
- perf(port): the race loads while its loading screen plays: race_preload prefetches the car(s), the stage's COMMON, the start sections (race_sections.inc), keepout, gimmicks, zones and the sound banks at B081_3 / B071_9 / B091_6 / the story tips; their textures and buffers are made a few ms a frame under GpuKeep and adopted by the race's arena; a windowed hand-over waits (frames go on) until they are made; zones parsed once, gimmick copies share buffers, event_scene_span reads only the EES headers (Tokyo TA white frame 620 -> 78 ms on the Mac)
- fix(port): story event scenes play their FLASH movies (088B's whole pre-race scene, the RearEvent flashbacks were black under the road), SLOW speeds, the exe's course (the race's area, A_STORY for the 13 flag-2 RearEvents), the race's car per CarData slot (rival tracks were drawn as the player's car in 16 scenes) and go on past a car track's end
- fix(port): B073_2_1 dress-up select: View cycles the colour chips of a part with several (chip_select00 from get_sel_color_num00, as the exe's sub_140426B10), the shown car takes the chosen colour and the part goes on in it (wheel_color / plate_frame_color); the handle resets the chip, Refuse to change resets the colour

## v0.2.22 (2026-12-08)

- fix(port): menu cars no longer draw the lit head / tail lamp parts (LIGHT, RUN: the exe shows them only with CarDisp +1280 / +1281 = +1512, off in the menus), so a pop-up car's lamps stop glowing through its closed lids; the new car screen's logo cache is kept out of the race's GPU arena (the model select's large logo turned black after a later race)

## v0.2.21 (2026-12-08)

- fix(port): ghost battle in Hiroshima: the ghost ramp table now has GID_RAMP 37 / 38 (Hs_Shinonome / Hs_Ujina); a Hiroshima search fell back to ramp 0 and listed and raced C1; the crown list gets Hiroshima too; ghost_session_check part J

## v0.2.20 (2026-12-08)

- fix(port): B051_13_1 (challenge other racers?) fills its DATA panel with the waiting cabinets' names, car status and small logos (one to three plates) instead of the document's placeholder Corvette ZR1; the attract's B041_8 rivals now carry title and status too

## v0.2.19 (2026-12-08)

- feat(port): heartbeat every 60 s to the configured server (version, launcher / menu / race / idle, the card while one is in) on its own thread; off in test windows unless WM_HEARTBEAT=1, [network] heartbeat = off to stop it
- feat(port): story cut-scenes' colour filters: POST_EFFECT types 1..4 (Grayscale, Sepia, Nega, Warp radial blur) over the 3D picture as the title scene manager's shaders (18 scenes; 015B's sepia flashback, 014's negative)

## v0.2.18 (2026-12-07)

- fix(port): story cut-scenes: a POST_EFFECT colour fade shows only on the frames its seed covers (015B / 080B / 092B kept a 50% tint for 200-450 frames); CAR_VISIBLE hides its car (098's rear scene drew two cars in one place); --event-scene and a sweep of all 144 scenes

## v0.2.17 (2026-12-07)

- feat(port): self-update: the launcher's Update downloads the newest release for this system, checks its Ed25519-signed manifest (size + SHA-512), replaces this copy (Windows / Linux file by file, macOS the .app), relaunches; the old files stay until the new version runs 5 s and come back after two failed starts

## v0.2.16 (2026-12-07)

- feat(port): the ghost rival list shows each ghost's own car (car_Icon.MED, 400x400, one every 2 frames as the exe's CarRenderingTexture) instead of the LMD's one placeholder R34 on every card

## v0.2.15 (2026-12-07)

- fix(port): the FD3S buzzes at high revs again (RX7_REV): the exe's no-buzz exception is CAR_ID 9 (PLC_JCESE, the Cosmo), not ECarType 9 (the FD3S)

## v0.2.14 (2026-12-07)

- fix(port): the story tips screen names the song the race will play (the episode table's or B021_1's), not always 22.Glare

## v0.2.13 (2026-12-07)

- fix(port): each card car's dress-up parts start from the command line's, not the previous car's / race's: a part taken off (carbon trunk, aero, bonnet, mirror, wing, neon, wheel, GT wing, plate frame) no longer stays until a restart

## v0.2.12 (2026-12-07)

- fix(port): Windows: no 'Not Responding' ghost window while a race loads (DisableProcessWindowsGhosting): on slow laptops the 5 s ghost swap flickered the screen, the desktop and the taskbar icon
- fix(port): the registered region is the car's (InfoCar text 4: Car.region_id / country, else the cabinet's; B075_1 prefecture or B075_3 country code, sub_1407217B0 / sub_1406A3850) instead of the stand-in ARG on the car data pages, ghost list, B071_8, B071_10, versus intro, ghost record and the rival mark; the number plate's place is the same field (sub_1406E5010); new [game] region setting (GAME tab Region: auto = the system's country, JP-01..JP-47, ARG..VNM, OCR) for the offline card and the cars made here
- fix(port): the EngineBlow and Orbis flash hooks of replay.cpp / replay.h that 7431e6b8 left out (their index entries were overwritten while the falling-leaves files were staged); 7431e6b8 also carries the cherry petals, fallen leaves and tyre leaves (falling_fx, tire_leaves)
- feat(port): the speed camera's flash (effect::common::Orbis sub_14015FAB0: a Time Attack's Check OK lights the screen red, Turnpike white at night, none at Hakone / Kobe / Hiroshima, x 0.8 a frame; WM_ORBIS_FLASH=off) and the blown engine's smoke (EngineBlow sub_140180930: the story rival's EventLast Blow, SInfoCarEffect +0x3C, and event scene POST_EFFECT 8, from the mufflers for the rest of the race; WM_ENGINE_BLOW=off); docs: HeadLightProj is the night HLT shaders, AuraMask / AuraEffect draw nothing (uPSDistortionAmouont is never set)

## v0.2.11 (2026-12-07)

- feat(port): the new-car model select's secret cars: the exe's 14 shift-lever commands (get_manufacturer_cars dword 1 / 2..31, secret_command_step 0x1402F6420) switch the slot to its hidden car (Subaru R2, HiAces, Pajero ...), SE 62; the lever from an H-shifter, the keyboard's gear keys 1..6 or a gamepad's right stick; scripts/port/secret_car_check.py
- fix(port): the cars without dress-up (sub_1400C3820: NSX NA1 / NA2, NC1, R35s, M4 ...) draw their stock parts whatever the card says: the NA1's .mdl has only aero_N / bonnet_N, so an aero kit or bonnet left it with no bodywork; the dress-up awards skip them as sub_1406F0D20; scripts/port/dressup_models_check.py

## v0.2.10 (2026-12-07)

- feat(lang): zh-CN art: ghost battle (mode / level / course / rival select, loading, VS, crown, trophy, stamps, dress-up, OCM, VS overseas ghost, bingo, Koshien, tutorials, ghost race results, OCM titles and name plates, crown / dress-up / expedition menu textures)
- fix(port): the pause menu's 'where you are' says 'In a race' (比赛中), not the ghost menu's Race button (开始比赛)
- feat(lang): zh-CN: the 26 msgdb texts the English patch had emptied or changed (tune-up lines, story synopsis, terminal labels, days left): 100% on both dumps
- feat(lang): zh-CN art: entry (card entry messages, car select cards and tags, car data pages: driving style, meters, AT / MT, stickers, notice tag; new car, DATA / INFO tabs, gold banners, name entry keys, scrap card / transfer explanations), attract (card bar, status icons, title notes, crown view), continue (card out / save, copy car panels, insert coin), cmn (network error, connecting, ghost battle messages, assist off, setting's 马力)
- feat(lang): zh-CN text: the 144 dress-up part names and the level text (レベル１..９) the English patch turned into English (src = the patched text, src_ja = the original's), coverage.py counts the original dump's Japanese too; pause menu / back-to-title / retire strings in port.json
- fix(port): the VS titles' car ids and the car display's roll-cage test take the CAR_ID (car_id_of_visual), not the VisualModelID: the 13 newer cars now match the exe's CAR_ID tables (Porsche / Fairlady Z / Supra / Skyline / BMW combination titles), and the M4 (VisualModelID 149) no longer always shows the roll cage
- feat(port): Import Language Pack... in the settings' GAME tab: the system's file dialog (macOS sheet, Windows IFileOpenDialog on its own thread, Linux zenity / kdialog) picks a pack's .zip, checked (a zip, a language pack's pack.json, made for this original dump), copied into ~/.wmport/packs replacing the older pack of the language (.bak until done), unpacked and checked on a thread, in use from the next screen when it is the language's; the Language row says which packs are installed; WM_TEST_OPEN_FILE and menu_controls_check.py pack_import
- fix(port): the car's own race meter and NA boost go by the CAR_ID, not the VisualModelID (exe InfoCar::database_to_local: +220 = the car table row of Car.visual_model; the 13 newer cars differ, so the 991 Turbo S got the Fairlady Z S130's METER_NORMAL_D134 and 930 / 964 / 991 / A90 read as NA); the tune-up's stock horsepower and parts icon likewise
- feat(lang): zh-CN art: versus, race HUD and shared screens (ramp signs, versus course loading, challenger / please wait / VS / promotion / motif, intrusion and trial versus messages and watermark, TA results, versus medals and fork, story / ghost ADVANTAGE, Kitami ride-along, boot notices, plate get)
- fix(lang): zh-CN art: the story tips' 早朝 is 早晨 like the time zone select
- feat(lang): zh-CN art: story mode (rival portrait card names, the 100 episode tips start lines and quotes, difficulty badges, tutorial, streak / loading, tuner name plates, tuning results, BGM / meter / ticket screens, continue ticket panel)
- feat(lang): zh-CN art: events, time attack, level-up (story finish / cut-in lines, titles, TA course cards and tutorial, event mode messages, attract rankings)

## v0.2.9 (2026-12-07)

- fix(port): the cars' own rims are drawn at their own size (exe sub_1400DBE00: no inch scale on the stock wheel when front and rear match), after-market wheels get the size-up tyres and scales, each wheel its own tyre; the web glTF export likewise
- fix(port): versus: the time zone / music (B091_5) and setting (B021_2) screens count down with [game] menu_timers = off too (they are shared with the other machines; off held both until a key)
- feat(port): LAN versus in the settings screen (SYSTEM: LAN Versus on / off, machine number, group, the other PCs' addresses and this PC's own, network interface, UDP port, multicast, firewall hint, the link in use now); text rows edit in place; [versus] written back, off removes node; from the next start

## v0.2.8 (2026-12-07)

- fix(port): the ghost battle menus play their theme (BGM 2, crown / OCM included), versus plays BATTLE (4) on entry and when challenged, ENTRY again when the winner goes back

## v0.2.7 (2026-12-06)

- fix(port): versus: the tune chosen on the setting screen reaches the other machines' simulation and every plate; the rival panel shows each opponent's power, grade and title
- feat(port): the game's text is smooth by default above 1360x768 ([window] text = smooth; pixels stays in the settings)

## v0.2.6 (2026-12-06)

- fix(port): ghost / crown / phantom races from the sub-centre ramps use the game's no-junction courses (264 / 266): from Shinjuku the car no longer drives into the unmodelled C2 tunnel; scripts/port/course_coverage_check.py sweeps every course for driving over empty ground

## v0.2.5 (2026-12-06)

- ci(port): compiler caches (ccache / sccache, MSVC /Z7 in CI); artifacts kept 3 days, the symbols as assets of the private repo's release
- fix(port): versus draws each opponent's own car (model, colours, parts from their status packets) instead of the player's; the sub-centre areas race on the game's no-junction courses (264 / 266), so the route stays on the loaded map
- fix(port): story races and their cutscenes use the episode's time of day (night episodes were always drawn in daytime)

## v0.2.4 (2026-12-06)

- feat(port): wheel force feedback like the arcade's (Enma's reactive params -> spring centre, stiffness, damper, kicks; SDL3 haptics) and gamepad rumble (motors and triggers), with settings
- fix(port): the goal's negative picture after the first race (its render target was freed with the race: black screen); gas leaves the new-title screen once its animation is done
- fix(port): races load the area of their course (start ramp / TA course, like the game) instead of guessing from the start position: the Ikebukuro crown start on the C1 drew Tokyo and left the car over empty ground
- fix(port): a headless / invisible test run on the player's own wmport.ini stays offline (test runs must name their config to reach a server)
- fix(port): races use the car's selected meter (CarSetting.meter: Racing(blue) and the other prize meters) instead of always the car's own

## v0.2.3 (2026-12-06)

- fix(port): each car keeps its own driver name (the name typed when it is registered), sent to the server and shown on its plates, like the game; card files store it per car
- fix(port): controllers that drop out come back without a restart: failed opens are retried, Windows reopens the controllers after a USB change and rescans when an open one disappears (G29 + Moza HGP: the shifter lost after a cutscene)
- fix(port): Windows: the road closures (keepout arrow walls) and junction signs are drawn (model names were read through a backslash path and never matched)
- feat(port): V-Sync off ([window] vsync = off, the settings' Off; the port caps the pictures itself, [window] fps_cap); the performance box shows the GPU and the graphics API
- fix(port): the launcher asks GitHub for the newest release on every start (the last answer only when asking fails), so a release within 6 hours of the last start is shown

## v0.2.2 (2026-12-06)

- fix(port): the ghost battle VS screen: the cars drive in before the DATA panels appear, like the game
- fix(port): ghost battles: the race HUD's rival panel and name tag show the ghost's driver, title and power instead of the player's
- feat(port): the launcher's text fields work like normal ones: copy / cut / paste / select all / undo (Cmd on macOS, Ctrl elsewhere), caret, mouse selection, paste filtered per field
- fix(port): wheels: a wheel, a separate shifter and pedals are read together (G29 + Moza HGP); unknown joysticks (a keyboard's joystick interface) are not read; bindings name their device

## v0.2.1 (2026-12-06)

- fix(port): story cutscenes longer than their car recordings play to the end instead of looping (episode 8's after-race scene)

## v0.2.0 (2026-12-06)

- fix(port): the showdown screen's animation, the menus and settings for the new features, docs
- fix(port): story: the race music after the front cutscene, the screens' order, and race cut-in portraits placed like the game on the original dump
- feat(port): the goal effect (the negative-colour flash and pause when you cross the finish line)
- feat(port): the barriers that close the wrong routes in races
- fix(port): Linux: render on the GPU when XWayland falls back to software GL (Ubuntu 24.04 GNOME: 13 fps before)
- feat(port): Back to title and Retire in the pause menu
- feat(port): menu timers can be turned off ([game] menu_timers, off by default): the menus wait for you
- feat(port): the launcher says when a new version is out (GitHub release) and keeps a list of saved cards to switch between
- feat(port): language packs on the original Japanese dump (English pack, self-contained Chinese art pack)
- feat(port): steering wheels (G29 with pedals and H-shifter) and non-Xbox pads (DualSense) on Windows, macOS and Linux
- feat(port): a keyboard bindings page (press a key to bind any action) and direct gear keys 1-6 / N
- feat(port): much more detailed crash reports (registers, code bytes, modules, build ids, recent events, settings, GPU driver) and the Windows minidump sent with them
- fix(port): the crash at the end of races on Windows (the audio thread read the race's freed sound banks)
- fix(port): a second car (and more) can be registered without a ticket from the car select's new-car card
- fix(port): 300 / 360 Hz displays and Wayland desktops present every refresh with vsync auto

## v0.1.5 (2026-12-06)

- feat(port): a Linux x86-64 build (X11 + OpenGL 4.5, PulseAudio, libcurl), released as wmport-linux-x64-<version>.tar.gz
- fix(port): the cars whose files are only in data_jp/car (FC3S, SA22, NA / ND Roadsters, MINI, MA61 ...) load and can be picked
- feat(port): the blinking lights across the road at the finish line (and the blue ones at Time Attack's section splits)

## v0.1.4 (2026-12-06)

- feat: crash reports: the port writes a report on a crash and sends it to the server; admin page
- fix(port): a story scene's cars 1..3 are the episode's race rivals, not ACTOR_k

## v0.1.3 (2026-12-06)

- fix(port): the original Japanese dump passes the data check; zh-CN works on it

## v0.1.2 (2026-12-06)

- fix(package): the Windows zip carries lang/, fonts/ and the input prompt icons

## v0.1.1 (2026-12-06) — first release

- fix(port): --machine-info without game data exits 1 instead of opening the first start's dialog
- feat(release): 6rr-port CI builds Windows and macOS and publishes releases to 6rr-port-release
- feat(port): random per-machine keychip with a machine report, and a game data check that blocks the start
- feat(port): a first start gets a card number of its own instead of the shared default
- fix(server): tell players apart behind the VPS proxy (crown lock release freed everyone's)
- feat(port): the launcher's default server is https://play.dyrox.cat
- fix(port): build_win.cmd fetches the deps again when stb_truetype.h or the Noto font is missing
- fix(port): the pause menu's SE play at once instead of piling up for the resume
- fix(port): 120 Hz bumper view double image: in-between pictures draw from the camera the step matrices really have (eye -R^-1 t, the non-orthonormal 3x3 kept), a camera riding on the car blended in the car's frame on the interpolated car pose; main camera, mirror and the rival marks' camera
- test(port): 120 Hz smoothness probes: WM_VIEW_LOG 'view world:' (fixed world points, mirror, rival cars per picture, bumper / other view), WM_VIEW_PROBE points, view_anchor_stats.py second differences and --table, smooth120_views.sh (every view mode)
- docs(port): 120 Hz ghosting: what was drawn at the step, the fixes, before/after anchor numbers and strips, what stays at 60; Frame Rate help names the HUD and far scenery
- feat(port): sharp text on pictures larger than the stage
- fix(port): 120 Hz in-between pictures draw the car-bound effects with the car (trails, head halos, after-images, strobes, backfire, sparks, tyre-mark tips, smoke, road shadow), rival marks follow the 3D, StarBlur decays per time, wheel roll unwrapped by speed, scrolling uv at the view position
- test(port): 120 Hz view probes: WM_VIEW_FORCE (headless pictures between two steps), WM_VIEW_LOG anchor and rival-mark lines
- feat(port): [window] frame_rate 60 / 120 / display: render-only interpolation between the 60 Hz steps (ViewClock, ReplayPlayer::set_view, render/interp.h); settings Frame Rate row, --frame-rate, perf overlay sim rate; pacer no longer locks 165 Hz to 180
- feat(port): resolutions in the display's real pixels and a full-frame Hor+ picture
- fix(port): menu 3D cars give their GPU resources back when replaced mid-screen (GpuPart); quick colour flicking on the new-car colour select ran the image pool out (sokol IMAGE_POOL_EXHAUSTED, stutter, untextured car)
- docs(port): the menus' mouse, name entry typing, car data setting pages, footer prompt rules and checks; name entry typing hint; scripts/ui/lmd_tree.py
- feat(flow): the device's glyphs also in message boxes' OK and tutorials' Skip (any layout with the cabinet's key icons; a filter apart from the screens' own); attract Start prompt
- feat(flow): footer prompts for keys the cabinet's footer leaves out (ghost lists' Back / Remove / Race, time zone's Music; zh-CN), WM_MENU_HINTS=mouse; menu_controls_check data_settings step
- test(port): menu_controls_check mouse step (a new card to the race by the mouse alone), pointer logs
