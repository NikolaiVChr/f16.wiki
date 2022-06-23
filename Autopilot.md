# AUTOPILOT
Notice that even when A/P is enabled you can control the airplane with the stick. When you let go of stick A/P will recalculate from current situation.

## The controls
- A/P (on select blocks only)
  - ON: Enable
  - OFF: Disable
- Pitch:
  - ALT HOLD: Hold current altitude
  - A/P OFF: Disable autopilot for both roll and pitch (on select blocks only)
  - ATT HOLD: Hold current pitch attitude
- Roll:
  - HDG SEL: Hold the heading selected on the (E)HSI with the HDG knob.
  - ATT HOLD: Hold current roll attitude
  - STRG SEL: Follow route if its active (on select blocks only)

## Conditions that will disable the autopilot or prevent it from engaging
- High alpha (Higher than 15 degrees)
- Refueling door open
- ALT FLAPS set
- Gear down
- Manual Pitch Override on
- Trim / AP DISC Switch ON
- When low speed warning tones sound

- ..this section may need more info
       
For more detailed help, click the `?` button in top right corner of the autopilot dialog in the menu.

## Terrain Following

Procedure:
- Mount the AN/AAQ-13 LANTIRN Nav Pod on left fuselage pylon. (not all blocks support it)
- Make sure the aircraft is somewhat level, and that all the conditions for A/P to engage is present.
- Stick input must be neutral.
- Set A/P to ALT HOLD
- Press ADV MODE (big square button above the AP controls in some blocks)

From the ALOW page ([[ICP|DED]] 2) you can change the altitude which it will try to keep when clearing peaks and ridges. Just edit TF ADV (MSL). Default is 500 ft.