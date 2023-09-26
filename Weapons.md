## Loading up weapons

There is two options
- Menu->F-16->Payload Presets
- Menu->Equipment->Fuel and Payload

When MP damage is enabled you cannot load stores in air.

## Selecting weapons

Use [[Mastermode buttons]] or key `w`. You can also select weapon on MFD WPN page top button on right side.

## Master-arm switch

It has 3 settings
- OFF - Weapons will not work.
- ARM - Weapons armed and ready if selected.
- SIM - Weapons simulate, they will not fire. But the aiming will be active.

The keyboard shortcut is `m`.

## Aiming the cannon
### EEGS
Once you have selected cannon and master-arm switch is ON and the MFD WPN page is set to EEGS, a timer will start and after around two seconds you will get the Enhanced Envelope Gun Sight (EEGS) funnel on the [[HUD]]. Keep you targets wingtips so that they touch the sides of the funnel, and keep your aircraft attitude movement stable for around one second, then fire a burst. This will give you the best chance of hitting.
The sides of the funnel is computed for a 35 ft wingspan, so if you are aiming at a larger or smaller aircraft you need to compensate for that. The 35 ft wingspan can be changed on the MAN page in the [[DED]].
### STRF
Once you have selected cannon and master-arm switch is ON and the MFD WPN page is set to STRF, fly near ground to get a pipper aim on the HUD, for prediction of where your rounds will hit.

## Releasing A/G ordnance
First, mount some armament. Secondly, make sure master arm (key 'm') is enabled. Thirdly select the arm (use 'w' key or click buttons 'A-A' or 'A-G' under the [[HUD]]). Fourthly make sure a target is designated, unless you want to use unguided bombs in CCIP mode, then a target is not needed.
For guided weapons, an internal battery needs to be powered on before being able to operate them. This can be done in the WPN page for each store. Start-up times and lasting times vary for each store. Once the battery runs out of charge, the weapon will not be able to guide itself anymore to the target, therefore manage your time wisely.

### Bombs
- For GBU-12 and GBU-24 make sure the laser is armed.
- Release mode can be set with WPN page, options are CCIP and CCRP.
  - CCRP: When getting close to target a vertical line will appear in the HUD. Align flight path indicator on the line, then hold in trigger (key 'e' or 'trigger'), when a small horizontal line on that line starts dropping down and reaches another line then it will release and you can let go of trigger.
  - CCIP: A line from FPM to a round pipper is displayed when close enough to the ground, maneuver the pipper to be over the target and release (key 'e' or 'trigger').
- SGL or PAIR mode can be set on WPN [[MFD]] page.
  - SGL: single release.
  - PAIR: double release.
- RP (ripple release) can be set on WPN [[MFD]] page.
  - The number is how many subsequent releases should be done.
  - If RP is greater than 1, then you can also in same [[MFD]] page set distance in feet between releases.
- AD (arming delay) can be set on WPN [[MFD]] page.
  - The number is delay in seconds, and when changed will be applied to all loaded bombs of same type as currently selected.

![Example WPN page with CBU-87](images/wpn-1.png)

### AGM-84D Harpoon
- Long range anti-ship, sea-skimming missile. It can be fired up to 120 NM distance from a locked target.
- Requires 30 seconds from being selected on the MFD to being ready to fire.
- To lock something set FCR mode to SEA to search for maritime targets and use the cursor to lock it up. Once Betty declares LOCK, the Harpoon can be fired.
- Optimal launch altitudes are between 500ft and 5000ft AGL. Ensure there aren't any significant terrain obstacles along the missile's flight path (hills, mountains, high islands). If flying really low towards a ship or frigate, a pull-up prior to firing is recommended to make sure the missile has proper room to cruise to the destination and can maintain a lock throughout the flight.

### AGM-154A JSOW (Joint Standoff Weapon)
- Long-range guided glide bomb. Can be launched by either inputting GPS coordinates in the "Program Target" dialog for a desired spot, or against a TOO (Target Of Opportunity) with a [[targeting pod (TGP)|TGP]] lock. Operational range varies from 70 NM max with GPS to about 34 NM max with TGP lock. Optimal release envelopes are as follows:
  - GPS lock: Release at or above FL420 with speed at or above M1.6 (70 NM and closer).
  - [[TGP]] lock (TOO): Release at or above FL340 with speed at or above M1.3 (34 NM and closer).

### AGM-158 JASSM (Joint Air-to-Surface Standoff Missile)
- Long-range guided cruise missile. Can be launched by inputting GPS coordinates in the "Program Target" dialog for the desired target. Max operational range is 200NM.
Optimal release envelope: at or above FL220 and speed not exceeding M0.9.

## A/A missiles
These are AIM-7 (Fox 1), AIM-120 (Fox 3) and AIM-9 (Fox 2).

When a target is in or nearly in maximum range a DLZ indicator will show up on the [[FCR]] and [[HUD]]. The number with the `>` symbol is the closing rate in kt. The triangle is the maximum range. The DLZ is below that divided into zones. From the triangle down to the first horizontal line is the zone is there is almost no chance the missile will hit. From that line and down to the rectangle you have a chance especially if the target do not evade. The rectangle is the zone where even if target evades there is a good chance it can hit. Below the rectangle is the minimum zone, where the target is too close for the weapon.

![DLZ](images/dlz-1.png)

### AIM-7
The Fox 1 AIM-7 require you to keep the target locked (STT) during its entire flight.
### AIM-120
The AIM-120 if fired without a lock (MADDOG mode), will lock onto anyone it sees in its flightpath.
### AIM-9
AIM-9 is fire and forget its whole flight. It can also be launched visually in BORE mode when radar is off. Just place the target within the big cross on the HUD and it will get an IR lock or look at the target with [[HMCS]].

AIM-9 has greater range if it is cooled, that can be done on the [[MFD]] WPN page. Coolant fluid don't last for longer than 1:30 hours though, so do this some minutes before you expect a "Within Visual Range" fight.

On the WPN page, SPOT can be toggled to SCAN. It will then perform a circular SEAM scan around where its seekerhead is directed to look until its uncaged. Note that SEAM Scan will reduce the seekerheads range.

Uncaging is normally automatic when it gets a solid track on the target, but it can be switched to manual by toggling TD to BP.

## TARGETING POD
See [[TGP]]