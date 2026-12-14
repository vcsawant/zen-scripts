# Wander bot: design

Date: 2026-12-14
Status: awaiting review

## Purpose

A Cronus Zen script for a second PS5 that turns its account into a moving
practice target in Call of Duty: Black Ops 7 private matches. The target
wanders unpredictably like a real player, fires occasionally, and never
trips the AFK kick, so the owner can practise trick shots against it from
their main console.

Success means:

- It runs for a full private match without an AFK kick.
- Its movement does not visibly repeat.
- It can be started, stopped and repositioned with one hand, without
  looking away from the main screen for long.
- It cannot do anything harmful in a menu if a match ends while it runs.

## Constraints

- The Zen sees controller input only. The script has no knowledge of
  position, facing, walls, death or respawn. Everything is timed and blind.
- No local GPC compiler. Code is checked statically here, compiled in Zen
  Studio and tested in game by the owner.
- The owner joins the private lobby by hand. The script does not queue,
  ready up or navigate menus.
- Controller layout on the bot account is Bumper Jumper Tactical Flipped:

  | Action | Button |
  |---|---|
  | Shoot | R1 |
  | Aim | L1 |
  | Jump | L2 |
  | Lethal | R2 |
  | Crouch / slide | R3 |
  | Sprint | L3 |
  | Melee | Circle |
  | Tactical | Cross |

## Out of scope

- An OLED tuning menu. Tuning is by constants at the top of the file.
- Saved settings. Nothing is persisted.
- Melee, lethal and tactical use.
- Any reaction to the other player.
- Selectable difficulty or movement presets.

## File

`bo7/wander_bot.gpc`, standalone, loaded into its own Zen slot. It shares no
code with `bo7/aim_jiggle.gpc`. It follows that script's conventions: `PS4_*`
button constants, `get_rtime()` accumulators for timing, a header comment
describing behaviour and controls, and a rumble-pulse combo for feedback.

## States

| State | Meaning | OLED |
|---|---|---|
| OFF | Script does nothing. All input passes through. Boot state. | `BOT OFF` |
| ON | Behaviour layers drive the controller. | `BOT ON` |
| PAUSED | Bot is enabled but the owner is touching the controller. Input passes through. | `PAUSED` |

Transitions:

- OFF to ON, and ON or PAUSED to OFF: touchpad click held for 1000 ms. The
  toggle fires once per hold, at the 1000 ms mark, not on release.
- ON to PAUSED: any real stick deflection beyond a deadzone of 20, or any
  real button press other than the touchpad.
- PAUSED to ON: 3000 ms with no real input.

On every transition out of ON, all scripted outputs are released in the same
cycle and all layer timers are reset, so nothing stays held.

The OLED is redrawn only when the state changes.

Rumble: one pulse when the bot turns on, two when it turns off. No rumble
for pause and resume.

The touchpad press is allowed through to the game. It shows the scoreboard
briefly and has no other effect.

## Behaviour layers

Four layers run every cycle while ON. Each has its own countdown timer and
picks its next action and next delay at random when the timer expires. The
layers do not coordinate, apart from the two rules noted below.

### Movement (left stick)

A new choice every 400 to 2500 ms.

| Choice | Weight | Stick |
|---|---|---|
| Forward | 45% | Y -100 |
| Forward diagonal, left or right | 25% | Y -100, X +/-70 |
| Strafe, left or right | 15% | X +/-100 |
| Backpedal | 5% | Y +100 |
| Stop | 10% | centred, for 300 to 1200 ms |

Sprint: 40% of forward and forward-diagonal choices tap L3 for 100 ms at
the start. A `sprinting` flag is set for the duration of that choice.

### Look (right stick)

A new turn every 500 to 3000 ms.

| Turn | Weight | X deflection | Duration |
|---|---|---|---|
| Small | 70% | +/-25 to 45 | 150 to 400 ms |
| Large | 30% | +/-70 to 100 | 300 to 700 ms |

Direction is random per turn. Deflection is multiplied by a `TURN_SCALE`
percentage constant, default 100, so the owner can match the bot account's
sensitivity with one value.

Pitch: 20% of turns add a Y nudge of +/-20 for half the turn's duration,
followed by the opposite nudge for the other half, so net pitch stays level.

### Actions (buttons)

One action every 2000 to 8000 ms.

| Action | Weight | Input |
|---|---|---|
| Jump | 50% | L2 for 100 ms |
| Slide | 25% | R3 held 250 ms, only if `sprinting` is set. Otherwise falls through to crouch tap. |
| Crouch tap | 25% | R3 for 100 ms, then again 400 to 1200 ms later to stand |

### Fire

One burst every 4000 to 15000 ms.

- R1 held for 200 to 900 ms.
- 50% of bursts hold L1 from 250 ms before R1 until R1 is released.

### Unstick

Every 10000 ms, regardless of the other layers, the look layer is overridden
with a large turn (X +/-100 for 500 to 900 ms, random direction), the
movement layer is set to forward, and L2 is tapped once.

## Randomness

The script uses its own linear congruential generator and a helper
`rnd(min, max)`, so behaviour does not depend on a built-in. The seed is the
accumulated cycle time of the touchpad hold that turned the bot on, mixed
with a counter that increments every cycle since boot.

## Outputs the script may produce

Left stick, right stick, R1, L1, L2, L3, R3, and rumble. Nothing else. In
particular it never presses Cross, Circle, Square, Triangle, Options, Share,
R2 or the D-pad, so it cannot confirm, purchase or back out of anything in a
menu.

## Tuning constants

All timing ranges, weights, the deadzone, the hold time, the resume delay,
the unstick interval and `TURN_SCALE` are `define`s grouped at the top of the
file with a one-line comment each.

## Verification

Static, before handing over:

- Every scripted output is released on every path out of ON.
- No output outside the allowed list.
- Timers cannot overflow or go negative.
- Weights in each table sum to 100.

In game, by the owner:

1. Script boots showing `BOT OFF` and the controller behaves normally.
2. Holding the touchpad 1 s starts the bot: one rumble, `BOT ON`, it moves.
3. Moving a stick pauses it at once with full manual control. It resumes
   3 s after release.
4. Holding the touchpad 1 s stops it: two rumbles, `BOT OFF`, nothing held.
5. A 15 minute run in a private match with no AFK kick.
6. It gets out of a corner within about 20 s on its own.
7. Left running through the end of a match, it changes nothing in menus.
8. Turn size looks natural. If not, adjust `TURN_SCALE`.

## Open items to settle in testing

- Default timing and weights are estimates. Expect one tuning round.
- Slide timing (R3 hold length while sprinting) may need adjusting to
  produce a slide and not a crouch.

## README

Add a `bo7/wander_bot.gpc` section covering purpose, the required layout,
the touchpad toggle, pause behaviour, the tuning constants and the test
checklist.
