# EA SPORTS FC Mobile – Xbox controller mapping for BlueStacks Air (Mac)

Ready-made BlueStacks Air control schemes that let you play **EA SPORTS FC Mobile** on an Apple Silicon Mac with an **Xbox Wireless Controller**, including sprint, skill moves, lobbed and driven passes, and shot variations.

FC Mobile has no native controller support, so these schemes map controller buttons to the game's on-screen touch buttons (taps and swipes) through BlueStacks' Controls editor.

## Choose a mapping

| Mapping | File | Sprint and skill moves |
|---|---|---|
| ⭐ **Recommended** | [`FCMobile-Xbox-BlueStacksAir-Recommended.cfg`](FCMobile-Xbox-BlueStacksAir-Recommended.cfg) | RT sprints, right stick does skill moves on its own |
| **Alternative** (original) | [`FCMobile-Xbox-BlueStacksAir.cfg`](FCMobile-Xbox-BlueStacksAir.cfg) | Hold RT, aim with the right stick, release RT to fire the skill |

The recommended mapping is the author's favorite. Both use the same on-screen button positions, so the setup steps and game settings below apply to either one.

---

## Recommended controller layout

![Recommended mapping in the BlueStacks controls editor](images/recommended-layout.webp)

| Xbox button | FC Mobile action | How it's mapped |
|---|---|---|
| **Left stick** | Move player | D-pad control on the virtual joystick |
| **A** | Pass / Switch | Tap on Pass |
| **Y** | Through pass / 2nd defender | Tap on Through |
| **X** | Shoot / Slide tackle (Clear) | Tap on Shoot |
| **RT** | Sprint | Tap on Sprint & Skill |
| **Right stick** | Skill move in that direction | Free Look control on Sprint & Skill |
| **LT** | Lob pass / cross | Swipe up on Pass |
| **D-pad down** | Driven ground pass | Swipe left on Pass |
| **LB** | Lob through ball | Swipe up on Through |
| **RB** | Through + swipe down | Swipe down on Through |
| **B** | Finesse shot | Swipe down on Shoot |
| **D-pad up** | Chip shot | Swipe up on Shoot |
| **D-pad right** | Power shot | Swipe right on Shoot |

In the screenshot, white dots without a label are swipe directions with no controller button. Pass + swipe down (pass and go) is only on the keyboard's **Down** arrow, and Pass + swipe right isn't assigned to anything; assign a gamepad button in the Controls editor if you want them.

## Alternative controller layout

| Xbox button | FC Mobile action | How it's mapped |
|---|---|---|
| **Left stick** | Move player | D-pad control on the virtual joystick |
| **A** | Pass / Switch | Tap on Pass |
| **Y** | Through pass / 2nd defender | Tap on Through |
| **X** | Shoot / Slide tackle (Clear) | Tap on Shoot |
| **RT (hold)** | Sprint | MOBA Skill pad on Sprint & Skill |
| **RT + right stick** | Skill move in that direction | Same MOBA Skill pad – aim with the right stick, **the move fires when you release RT** |
| **RB** | Lob through ball | Swipe up on Through |
| **LB** | Through + swipe down | Swipe down on Through |
| **B** | Driven ground pass | Swipe left on Pass |
| **LT** | Pass + swipe right | Swipe right on Pass |
| **D-pad up** | Chip shot | Swipe up on Shoot |
| **D-pad down** | Finesse shot | Swipe down on Shoot |
| **D-pad right** | Power shot | Swipe right on Shoot |

Gesture names can change between FC Mobile versions, and some online guides are out of date. The game shows the name on the button as you swipe (for example, Pass + swipe left shows **Driven Ground Pass**), so trust that if it differs from these tables.

### Sprint and skill: how the two mappings differ

The **recommended** mapping uses separate controls for sprint (RT) and skills (right stick), so you don't have to release RT to perform a skill. The trade-off is that both controls touch the same button. If you get accidental passes or shots when using them together, try the alternative mapping.

The **alternative** mapping avoids that. Putting a Tap (for sprint) and a separate swipe control (for skills) on the same Sprint & Skill button creates **two virtual fingers on one button**, which FC Mobile can read as a pass or a shot. The **MOBA Skill pad** uses a single finger: holding RT presses the button (sprint), and the right stick slides that same finger. FC Mobile only registers the skill swipe when the finger lifts, so **release RT to perform the skill, then press RT again to keep sprinting**.

---

## Requirements

- Apple Silicon Mac (M1 or newer) with **BlueStacks Air**
- **Xbox Wireless Controller** paired over **Bluetooth** (System Settings › Bluetooth). BlueStacks Air lists Xbox controllers as wireless only.
- FC Mobile installed from Google Play inside BlueStacks Air

## How to import

1. Open FC Mobile in BlueStacks Air and start a Skill Game or Friendly so the on-screen buttons are visible.
2. If you're in fullscreen, exit it (**Fn + F**) so the side toolbar is visible.
3. Click the **Game controls** icon on the side toolbar and open the **Controls editor**.
4. Use the **Import** icon next to *Control scheme* and select `FCMobile-Xbox-BlueStacksAir-Recommended.cfg` (or `FCMobile-Xbox-BlueStacksAir.cfg` for the alternative).
5. Switch the editor to the **Gamepad** tab to check the bindings, then **Save**.

## Required FC Mobile settings

The mapping taps fixed screen positions, so FC Mobile's buttons must be the same size and in the same place as when these schemes were made. In FC Mobile, open **Settings › Gameplay** and match these exactly:

| Setting | Value | What the game shows when set correctly |
|---|---|---|
| Game Controls | **Off** | Virtual Stick on the left and Skill Move Button on the right |
| Gestures Only | **Off** | Shoot and Pass buttons enabled, in addition to Gestures |
| Tap/Double-Tap Gesture Passes | **Off** | Pass types will be decided by the AI |
| Virtual Stick Size | **Off** | Virtual Stick is smaller in size |
| Floating Virtual Stick | **Off** | Virtual Stick is anchored to a location |
| Button Size | **On** | Game buttons are larger in size |
| Large Button Spacing | **Off** | Apply normal button spacing |

Why these matter:

- **Button Size On** and **Large Button Spacing Off** set where the Pass, Through, Shoot and Sprint & Skill buttons sit. If either one is different, the taps and swipes miss their buttons.
- **Floating Virtual Stick Off** keeps the movement stick in a fixed spot for the left-stick mapping.
- **Tap/Double-Tap Gesture Passes Off** stops a swipe that ends on the pitch from turning into a pass to that spot.

Also check **Team Skill Moves** so each direction you use has a skill move assigned.

### Missing run circle or free-kick aiming line?

FC Mobile stores settings per device, so a fresh install in BlueStacks starts with default visuals. If the circle under your players or the free-kick aiming line doesn't appear, reset **Settings › Gameplay** to default, then set the values above again. If it still doesn't show, clear FC Mobile's cache from BlueStacks' Android Settings › Apps (not *Clear data*) and restart the game.

## Tuning

Positions are stored as percentages of the screen, so they should carry over to most displays, but a different aspect ratio may need small adjustments.

| Control | Recommended | Alternative |
|---|---|---|
| Swipes | Speed 130, Hold = true | Speed 130, Hold = true |
| Sprint & Skill | Free Look: Sensitivity 1, Speed 35, Delay 50 | MOBA Skill pad: Radius 8, Speed 200, Quick cast |
| Movement D-pad | Speed 150 | Speed 150 |

- **Getting a normal pass/shot instead of the variation?** Lower the swipe speed or make the swipe slightly longer.
- **Swipe sends the ball to a random spot?** The swipe is leaving the button: shorten it (or, in the alternative mapping, lower the Skill pad radius).
- **Skill moves fire in the wrong direction?** Push the right stick fully in one direction; half-presses and diagonals are less reliable.

## Notes

- The alternative mapping is **gamepad only**: it has no keyboard bindings. The recommended mapping also keeps a few: the arrow keys (skill moves, with **Up** and **Down** also triggering Pass swipes) and **V** (Free Look).
- Tested on BlueStacks Air with the FC Mobile 26 button layout.
- FC Mobile on BlueStacks is not an EA-supported platform. Link your club to an EA Account before switching devices.

Contributions and tweaks for other controllers (DualSense, etc.) are welcome – open an issue or pull request.
