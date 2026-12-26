# Hand Poser — pose the player's hands in RE Engine games with sliders

> 🔧 **Still being worked on, while already in use.** Used with Visceral RE8 (Resident Evil Village VR) to pose the
> hands for each gun and reload spot; other RE Engine games have not been tried yet. Removing the script's file from the
> game's `reframework\autorun` folder undoes everything it does.

<img src="docs/app-window.png" width="460">

A small desktop window plus one REFramework script. Press **LEFT HAND** and the left wrist and every finger joint of the left hand get
a row with three sliders, X, Y and Z in degrees, already set to where the game has that finger right now. Move a slider
and the finger follows, live, and stays there while the game's own animation keeps running around it. Add any other
joint from the list (type part of its name to find it), take rows away with the cross, **RESET** one to zero. While you
drag a slider, the rows of the joints it carries along light up amber. **UNDO** and **REDO** go back and forth through
your last 200 changes. Every change is saved by itself and comes back next time; **SAVE BUILD** keeps a named pose to
**LOAD** later. Close the window and the game has its hands back.

Made for tuning hand and finger poses in our VR mods (2026-10-16): with Hand Freeze holding the controllers still and
Window View hanging this window inside the headset, fingers can be posed without taking the headset off. Inspired by
the poser inside alphaZomega's EMV Engine, which lives in REFramework's own menu; this one is a separate window so it
can be used that way.

## Get it

Download the zip from [Releases](https://github.com/TefMeister/hand-poser-vr/releases), unzip it, right-click
`install.ps1` and choose **Run with PowerShell**. A **Hand Poser** icon appears on the desktop; no administrator rights
are needed. Or build it yourself: `build.bat` (only the C# compiler that ships with Windows) then `install.ps1`.

The game needs [REFramework](https://github.com/praydog/REFramework) installed (the `dinput8.dll` in the game folder).

## Use

1. Start the game (RE2, RE3, or any other RE Engine game with REFramework; only RE2 and RE3 are the ones we run).
2. Double-click **Hand Poser**. The top line names the game it found; if it found none, press **GAME FOLDER...** and
   pick the game's install folder.
3. Press **PUT THE SCRIPT INTO THE GAME** once. It copies `hand_poser.lua` into the game's `reframework\autorun` folder.
   Restart the game, or open REFramework's menu (Insert) and press **Reset scripts**. The top line turns green:
   *re3 · pl2000 · connected*.
4. Load into the game so there is a character, then press **LEFT HAND** or **RIGHT HAND** (the wrist and all the
   finger joints; the arrow beside each jumps to a finger). ⚠️ A held wrist is turned the same way every frame, so the controller can no
   longer turn that hand (its row says so); remove the row (✕) to give the hand back to the controller. Or open **ANY JOINT ▼**, type part of a name, pick one from the list and press **ADD**.
5. With Visceral RE8 in Village, the **LEFT HAND, DOCKED** box follows where the left hand is docked on the gun (slide,
   magazine, pouch rounds, handle, a pair's landing spot) and moves and turns the wrist there, for that gun and spot only.
   It was the separate Dock Poser window until 2026-10-28.
   A free left hand near a part of the gun is named too (2026-11-09, Village b101 and up): the top line says *left hand: ready, in
   the slide from the left area*, and the pose kept there is that gun's for that area only (`<gun> @ ready at <area>`), falling
   back to the gun's plain ready pose, then to `any gun @ ready`. The same for a hand docked on a part with the trigger up
   (`<gun> @ ready on slide`). Freeze the hand with Hand Freeze while it is in the area, pose it, and it is saved under that name.
   From Village b104 both hands are named at the holsters too (*left hand: at the right hip holster*, saved as
   `<gun> @ at right hip holster`, falling back to `any gun @ at right hip holster`; with no gun in hand `no gun @ at ...`), and
   the right hand in a gun zone while the left holds the gun (`<gun> @ right hand ready at drum`). A gun zone wins over a holster.
   When no file is kept for both hands' spots together, each hand loads its own; a spot never posed starts from that fall-back.
   While Village's block is held (LT on its own, arms up) both hands are at the **guard** spot, one pose for the two hands per gun
   (`<gun> @ guard`, falling back to `any gun @ guard`; `no gun @ guard` bare-handed). It wins over every zone and holster.
5. Drag the sliders. X, Y and Z are the joint's local turning angles in degrees, −180 to 180; arrow keys nudge by half a
   degree, Page Up/Down by five.
6. Type a name next to **build name** and press **SAVE BUILD** to keep the pose; pick it under **saved builds** and press
   **LOAD** to get it back. The autosave needs no button.

Builds and the autosave live in `%APPDATA%\HandPoserVR\<game>\`, one folder per game.

## Posing from outside the window (a robot session, a script)

Write `reframework\data\hand_poser\remote.json` in the game folder: `{"seq": 7, "set": {"L_IndexF1": [0, -5, -60],
"L_Thumb2.y": 30}}` (a new `seq` each time; a joint gets three angles in degrees, or `joint.x` / `.y` / `.z` one number).
The window takes it exactly like a slider move: the rows change, the game gets the pose at once, it is autosaved under the
gun and spot the hand is at, UNDO takes it back. The answer is `remote_done.json` beside it (`ok`, how many were set, which
pose file it went to, a note naming any joint it did not know). Added 2026-11-23 so a session with nobody at the mouse
poses THROUGH the window instead of writing pose files around it; `test\remote_test.sh` checks it against the pretend
game `[verified-live 2026-11-23, pretend game, 4 checks]`; not yet used on a real game.

**The spare magazine (2026-11-23).** With Visceral RE8, a third box under MAGAZINE IN HAND, **SPARE MAGAZINE**, moves and turns
the spare that is carried beside the held or seated magazine (six sliders, one set for every gun; the game shows a change
within half a second, Visceral RE8 b146 and up). Until then that place could only be set in the game's own REFramework menu.
The remote input takes it too: `"spare": {"x": 3, "rz": 20}`, and the magazine box as `"mag": {"y": 3.5, "pitch": 113}`.
`[verified-live 2026-11-23, Village, robot hands, n=1: twelve places set from outside, each seen in the game]`

**The docked wrist from outside (2026-11-23).** The remote input also takes the LEFT HAND, DOCKED box: `"dock": {"y": 1.5,
"rz": -20}` (the numbers its sliders show: cm and degrees, for the gun and spot the hand is docked on right now), and `"dock": {}`
only asks. Every answer carries `"dock": {"gun", "spot", "docked", "x", "y", "z", "rx", "ry", "rz"}`: what the sliders show.
`[verified-live 2026-11-23, Village, robot hands, n=1: one slider set and read back]`

**A pose that follows the pull (2026-11-23, with Visceral RE8 b148 and up).** While a pistol's magazine slides along the grip, the
left hand is shown BETWEEN two kept poses by how far out the magazine is, not by time: from the pose it had with the magazine
seated (*spare in hand, docked on the magazine*, or *ready on magazine* / *magazine* without a spare) to the pose of the spot it is
in (*spare in hand, pulling the magazine out*, or *magazine in hand*). So: pose the docked hand, pose the pulled hand, and the
fingers close steadily in between; going back in they open again. With the window open the blend is off (the window shows the pose
being set); a file `reframework\data\hand_poserlend_preview.json` (any content) turns it on with the window open too.
`[verified-live 2026-11-23, Village, robot hands, the LEMI: 15 / 43 / 76 % out pictured]`; not worn.

## How it works

- **The window** (`app\`, C#) writes `command.json` into the game's `reframework\data\hand_poser\` folder on every change:
  which joints to hold, at what angles, and which joints it wants to read. It reads `state.json` from the same folder:
  the game name, the character, the whole skeleton (every joint and its parent) and the live angles of the joints it
  asked about. The parent links are what lights up the children while you drag.
- **The script** (`reframework\autorun\hand_poser.lua`) finds the player the way EMV Engine does (the game's
  `PlayerManager`, with RE4, RE7 and RE8 fallbacks), lists the joints of its transform, writes `state.json` about once a
  second, reads `command.json` every three frames, and writes each held joint's local Euler angle at
  `LateUpdateBehavior` and again at `PrepareRendering`, after the animation has run: the timing EMV's poser proved.
  Joints that are not held are never touched. Its own small section in REFramework's menu shows what it is holding and
  has a **Let go of everything** button.
- A freshly added joint is only *read* until the game has reported its angle; then it is held at that angle, so adding
  a finger never makes it jump.
- The sliders are drawn by the app itself (`app\Skin.cs`, 2026-10-25). The stock Windows slider paints itself white for a
  moment before its dark colours, and Window View photographs the window many times a second, so that moment showed as a
  random white flicker. The window's background is the app's own icon, finely pixelated and still
  (the scan lines and rolling light came off on 2026-10-25, to spare the headset: a still window costs Window View
  nothing while nobody touches it).
- Finger groups (2026-10-25, Tefa: *"one slider bends a whole finger and all its joints follow"*): joints whose names
  differ only in a trailing number (`L_IndexF1..3`, `l_hand_index_0..2`) get a **bend all** bar above the joints. Drag it
  and every joint of that finger turns by the same amount on the chosen axis (**axis X / Y / Z**, remembered per finger),
  their own sliders following live; let go and the bar springs back to 0, so it nudges as often as needed. UNDO takes a
  whole drag back.
- **From the hand** (2026-10-25, Tefa: *"can the other sliders that are affected also change their values in real time"*):
  a joint's own angles never change when a joint above it turns, so each row also shows the joint as turned from the hand,
  reported by the game several times a second while anything is held, which does change live.
- **One pose per gun** (2026-10-25, Tefa: "how do i save hand poses for guns individually?", then "yes please make it
  automatic!"): with **EACH GUN KEEPS ITS OWN POSE** ticked (on by default), the game script reports the gun in the right
  hand and every change is also saved as that gun's pose (`%APPDATA%\HandPoserVR\<game>\guns\<gun>.json`). Drawing
  another gun brings its own pose back; a gun never posed starts from the pose in hand. The status line says whose pose is
  shown. Named builds still work as before. Village reads the gun from the VR mode's `re8vr.weapon`.
- **Poses without the app open** (2026-11-01, Tefa: "yes"): every gun pose the app saves is also copied into the game's
  `reframework\data\hand_poser\guns\`, and the in-game script loads the gun's (and spot's) pose itself whenever the gun or
  the left hand's spot changes, the same choice the app makes. So the poses work in play with the app closed; the app is
  only needed for tuning, and its own command, a moment later, still wins. The log says `[hand_poser] own pose loaded: <gun>`.
- **Plain names** (2026-10-25, Tefa: *"R_IndexF1 is something that i don't know what it is until i try it"*): every row and
  finger bar says what the joint is ("Right index finger: knuckle (base)", "Left thumb: tip joint", "Left wrist (turns the
  whole hand)"), with the game's own name after it; the joint list shows them too, and its filter finds "index", "thumb" or
  "wrist". `app/JointNames.cs` knows Village's and RE2 / RE3's names and the body's.
- **Controller buttons** (2026-10-25; the buttons of 2026-11-09; the sticks, sections and one undo 2026-11-24, Tefa). In
  Window View's controller mode (left stick click; Window View 1.14 or newer):
  - **LT** (left trigger, at the blue dot): ticks / unticks the SECTION under it (a finger box, the docked wrist, a magazine
    box). Every section has its tick on the left of its title; the ticked sections are shaded dark yellow.
  - **Left stick**: picks a slider (a bright yellow frame) inside the ticked sections, in screen order, skipping the sections
    not ticked; with none ticked, inside the part clicked last. Held, it keeps moving.
  - **Right stick**: tunes the picked slider (left / right -1 / +1, up / down +5 / -5, held repeats); with sliders ticked in
    the sections, it moves the ticked ones together.
  - **A**: ticks / unticks the picked slider, to tune several at once.
  - **X**: undo on the last slider used (the window's ↶), **Y**: redo (↷). Only the last slider (or the ticked set moved
    together) keeps its steps: moving another one forgets them, and so does another gun or spot.
  - **B**: unticks the sliders of the highlighted section(s) (the section ticks stay). CLEAR ALL TICKS on the window clears all.
  - **A grip held** (a window carried in Window View): nothing here answers until it is let go.
  - **RT** (right trigger, at the red dot): the left mouse click, the only click. A and X send no right click here.
  (`app/Nudge.cs`, `app/NudgeNav.cs`, `app/SliderUndo.cs` read Window View's shared block; `test
av_test.py` checks it with a
  pretend block and a pretend game.) The finger boxes' BEND ALL bars are gone (2026-11-24); their tick is the section tick.
- **Numbered spots** (2026-11-24): every hand spot of a gun has a fixed number (L1... left hand, R1... right hand, H1-H4
  the holsters, A the ammo pouch, M the map, F first aid), shown on the hand's line here and in Animation & Timing and Grip
  Zones. The SPOTS buttons pick a spot to tune its pose; FOLLOW THE GAME goes back to where the hands are. (SHOW, the hand
  put on a picked spot without the reload, was tried the same day and taken out: Tefa, *"isn't working as i imagined it to"*.)
- **The window fits its columns** (2026-11-24): it is as tall as the taller column needs, so nothing scrolls in the
  headset; CLEAR ALL TICKS ends the left column and the builds end the right, on the same bottom line.
- The icons of the four helper apps (Hand Poser, Grab Zones, Window View, Hand Freeze) share one tile, a dark rounded
  square with a blue edge; `tools/family_icons.py` draws all four.

## Tested

- `dist\HandPoser.exe --selftest <folder>`: 22 checks on the parts that need no game (skeleton reading, children,
  first angles from the game, holding, clamping, undo, redo, builds, autosave, the command file, a half-written state
  file). All pass (2026-10-16; 27 checks on 2026-11-01; 30 checks on 2026-11-12 for v0.4).
- `test\fake_game.py <folder>` pretends to be the script; `HandPoser.exe --game <folder>\FakeGame --demo` adds the left
  fingers and turns one. The fake game saw both commands, with the first angles taken from it (2026-10-16).
- In use with Visceral RE8; not yet run in another game. The joint names the quick-add buttons look for (`l_hand_index_0` ... `r_hand_thumb_2`,
  `l_arm_wrist`, `r_arm_wrist`) are the ones RE2's player skeleton uses; other RE games may differ, and then the list
  under **ANY JOINT ▼** is the way in.

## Limits (for now)

- Holding is absolute: the held joint stays at the slider's angle whatever the animation wants. Blending with the
  animation, warning when fingers overlap, and nudging them apart automatically are later steps.
- Hands first: the quick-add buttons know the hands; everything else is added one joint at a time from the list.
- RE Engine games only, through REFramework. The window itself knows nothing about the game and could talk to another
  engine's script with the same two files.

## Virus scanners may flag this download

We asked about 74 virus scanners about this download (version v0.11, asked 2026-12-26). Most find nothing, and neither does Windows' own scanner. These flag it as possibly not safe:

- `HandPoser-v0.11.zip`: Kingsoft: malware.kb.c.841; Malwarebytes: MachineLearning/Anomalous.100%

Every label above is a general one, a guess from the file's shape, not the name of one particular known virus. Small, new programs without a paid maker's certificate get such labels, and so do tools that reach into a running game. We do not pay for a certificate, so this will likely stay.

What you can do:

- Read the source in this repository; the download is built from it.
- Ask the scanners yourself: look the file's fingerprint (SHA-256) up at virustotal.com.
- A newer version is a new file and can get other answers than the ones above.
- If your own virus scanner stops it, do not switch the scanner off for us. Open an issue here instead.

Fingerprint of `HandPoser-v0.11.zip`: `839a5b2428b80cd1492caa41365ff0ede0e1f041fbfc4318561b0da02383040b`

## Credits

- **alphaZomega** — [EMV Engine](https://github.com/alphazolam/EMV-Engine), whose poser (freeze joints, pose by local
  Euler angles, undo, saved poses) this tool is modelled on. Nothing is copied; the timing and the approach are learned
  from it.
- **praydog** — [REFramework](https://github.com/praydog/REFramework), which runs the script.
- The screenshot was taken with a stand-in game.

If you should be credited here and are not, open an issue on this repository and it will be fixed.

## Licence

MIT for everything in this repository that we wrote. REFramework and EMV Engine are their authors' and are not included.
