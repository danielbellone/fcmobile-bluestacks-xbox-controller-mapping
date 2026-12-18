# EA SPORTS FC Mobile – Xbox controller mapping for BlueStacks Air (Mac)

A ready-made BlueStacks Air control scheme that lets you play **EA SPORTS FC Mobile** on an Apple Silicon Mac with an **Xbox Wireless Controller**, including sprint, skill moves, lobbed and driven passes, and shot variations.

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

## Recommended in-game settings

- **Settings › Gameplay:** make sure *Gestures Only* is **off** (the scheme needs the on-screen buttons).
- If stray swipes ever pass the ball to a random spot, turn off tap-to-pass / gesture passing in the same menu.
- Check **Team Skill Moves** so each direction you use actually has a skill move assigned.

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

- This scheme is built for the **gamepad**. Some swipes also have keyboard arrow keys assigned, and several of them share the same arrow key, so keyboard play with this file may trigger more than one action. Use the Gamepad tab.
- Tested on BlueStacks Air with the FC Mobile 26 button layout.
- FC Mobile on BlueStacks is not an EA-supported platform. Link your club to an EA Account before switching devices.

Contributions and tweaks for other controllers (DualSense, etc.) are welcome – open an issue or pull request.
