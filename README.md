# EA SPORTS FC Mobile – Xbox controller mapping for BlueStacks Air (Mac)

A ready-made, gamepad-only BlueStacks Air control scheme that lets you play **EA SPORTS FC Mobile** on an Apple Silicon Mac with an **Xbox Wireless Controller**, including sprint, skill moves, lobbed and driven passes, and shot variations.

FC Mobile has no native controller support, so this scheme maps controller buttons to the game's on-screen touch buttons (taps and swipes) through BlueStacks' Controls editor.

**File:** [`FCMobile-Xbox-BlueStacksAir.cfg`](FCMobile-Xbox-BlueStacksAir.cfg)

---

## Controller layout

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
| **B** | Driven lob pass | Swipe left on Pass |
| **LT** | Driven ground pass | Swipe right on Pass |
| **D-pad up** | Shoot + swipe up | Swipe up on Shoot |
| **D-pad down** | Finesse shot | Swipe down on Shoot |
| **D-pad right** | Power shot | Swipe right on Shoot |

Gesture meanings follow EA's published FC Mobile button controls. Check your in-game controls screen if EA changes them.

### Why the sprint / skill setup works this way

Putting a Tap (for sprint) and a separate swipe control (for skills) on the same Sprint & Skill button creates **two virtual fingers on one button**, which FC Mobile often reads as a pass or a shot. The **MOBA Skill pad** uses a single finger: holding RT presses the button (sprint), and the right stick slides that same finger. FC Mobile only registers the skill swipe when the finger lifts, so **release RT to perform the skill, then press RT again to keep sprinting**.

---

## Requirements

- Apple Silicon Mac (M1 or newer) with **BlueStacks Air**
- **Xbox Wireless Controller** paired over **Bluetooth** (System Settings › Bluetooth). BlueStacks Air lists Xbox controllers as wireless only.
- FC Mobile installed from Google Play inside BlueStacks Air

## How to import

1. Open FC Mobile in BlueStacks Air and start a Skill Game or Friendly so the on-screen buttons are visible.
2. If you're in fullscreen, exit it (**Fn + F**) so the side toolbar is visible.
3. Click the **Game controls** icon on the side toolbar and open the **Controls editor**.
4. Use the **Import** icon next to *Control scheme* and select `FCMobile-Xbox-BlueStacksAir.cfg`.
5. Switch the editor to the **Gamepad** tab to check the bindings, then **Save**.

## Required FC Mobile settings

The mapping taps fixed screen positions, so FC Mobile's buttons must be the same size and in the same place as when this scheme was made. In FC Mobile, open **Settings › Gameplay** and match these exactly:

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

| Control | Setting in this file |
|---|---|
| Swipes | Speed 130, Hold = true |
| MOBA Skill pad (Sprint & Skill) | Radius 8, Speed 200, Quick cast |
| Movement D-pad | Speed 150 |

- **Getting a normal pass/shot instead of the variation?** Lower the swipe speed or make the swipe slightly longer.
- **Swipe sends the ball to a random spot?** The swipe is leaving the button: shorten it (or lower the Skill pad radius).
- **Skill moves fire in the wrong direction?** Push the right stick fully in one direction; half-presses and diagonals are less reliable.

## Notes

- This scheme is **gamepad only**. All keyboard bindings have been removed, and only controls with an Xbox button assigned are included.
- Tested on BlueStacks Air with the FC Mobile 26 button layout.
- FC Mobile on BlueStacks is not an EA-supported platform. Link your club to an EA Account before switching devices.

Contributions and tweaks for other controllers (DualSense, etc.) are welcome – open an issue or pull request.
