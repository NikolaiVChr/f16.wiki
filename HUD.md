# Head Up Display
The speed in the HUD is calibrated airspeed per default, and always when gear is commanded down. It can be switched on the HUD control panel right of the flightstick.

## Text upper left side:
- Current G force.
- `*` symbol, meaning the HUD is sensor of interest (SOI).

## Text left side:
- 'NAV' or 'ARM' depending on masterarm. But 'BRAKES' if parking brakes are on, and 'F 20 G' if
--- gear is deployed, 'F' for flaps, '20' for 20 deg extended and 'G' for gears down.
- Mach number.
- Max G-Force number achieved. Can be reset using WARN RESET switch located on the ICP (center control panel with the number buttons on it).
- Selected weapon.
- Blinking FUEL if bingo fuel.
- Direction and distance to you from bullseye.

## Text Right side:
- AR XXXXX is the CARA radar altimeter altitude above ground.
- CARA ALOW.
- B XX.X is slant range to steerpoint. Callsign if masterarm.
- ETA to next steerpoint. TA XX if masterarm on, XX stand for 1000s ft of target altitude.
- 023>2 means 23 NM to next steerpoint number 2. F034.2 if masterarm on, means 34.2 NM in slant range to target.
- Type of target if masterarm on.

## Text Center:
- LIMIT if Vne exceeded. Be careful, exceeding Vne has high chance of damaging the aircraft.
- NO RAD if the aircraft radar is off.
- FLY UP if collision with terrain is eminent.
- FUEL if bingo. This can be clicked away using WARN RESET switch located on the ICP (center control panel with the number buttons on it).
- WARN if a serious flight control issue is detected. This can be clicked away using WARN RESET switch located on the ICP (center control panel with the number buttons on it).

## Text Bottom
- Here DED DATA will be shown, if enabled. Or PFLD if that has been selected.
  
## Localizer in HUD
- HSI: To enable localizer in HUD turn the mode knob on centerpanel left of the HSI.
- EHSI: To enable localizer in HUD click the 'M' knob on centerpanel EHSI.
- It can show both glidepath and ILS, with vertical and horizontal lines.
- If a line is centered on the FPM and segmented it means it's invalid.
- If a line is not centered but segmented it means it's valid but out of range.
- If a line is not segmented, it's in range and valid.
- Keep the lines centered on the FPM to aim for the localizer beams.

## FLIR in HUD
[[FLIR in HUD|FLIR]]

## Controls that effect HUD
These are located on left cockpit panel except DRIFT C/O which is on the ICP panel (below the HUD).
### HUD VELOCITY
Can switch the HUD scale to show true or ground speed.

### HUD SCALES
Can switch the HUD Velocity, Altitude and Heading scales off, the digital readouts will remain though.

### HUD FPM
Can switch off the ATTitude lines and/or the Flight Path Marker.

### HUD ALT
- RDR sets the altimeter scale to CARA whenever that is available.
- BARO sets the altimeter scale to barometric.
- AUTO sets the altimeter scale to thermometer CARA at low AGL and barometric at higher AGL.

### HUD DED
Will show the [[DED]] display content onto the HUD.

### HUD PFL
Will copy the [[Pilot Fault List Display|Warnings#Faults]] onto the HUD.

### DRIFT C/O
Drift cutoff will force flightpath marker and pitch ladder to stay in the middle of the HUD.

## Examples
### Ready for takeoff
On left side the thermometer radar altitude scale is shown, it is only shown at low altitudes. It is currently around 0 ft, the `T` symbol at 500 ft is the CARA ALOW setting.

At top it is seen the magnetic heading is 145. The upper-left `*` means the HUD is Sensor of Interest, so you will need to switch SOI to move the radar cursor on the [[MFD]]. The horizon line is on the runway, that means the runway not level, but going upwards from us.

On left side the speed tape shows 4, that means 4 kt of wind since we are still. Upper left shown 1.0 G currently and mid-left 0.00 Mach and 1.0 G force maximum pulled. BRAKES tells us the parking brakes are on.
![Ready for takeoff](images/hud-1.png)