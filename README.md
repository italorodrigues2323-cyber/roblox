# Frontier Hunt FPS scripts

Source snapshot exported from the open Roblox Studio place.

## Included systems

- Blaster and AutoBlaster client controllers
- Viewmodel, equip, idle, shoot, and reload animation controllers
- Camera recoil and viewmodel bobbing
- Reticle, hitmarker, ammo HUD, and touch input handling
- Raycast/spherecast shot logic, tracer and impact effects, sound helpers
- Server-side shot, reload, target, and argument validation

The shot system uses raycasts with visual beam effects; it does not simulate physical bullet parts.

## Studio assets not included here

The Studio place still contains the weapon models, viewmodel meshes, animation assets, sound objects, GUI instances, and Tool attributes. This repository snapshot contains the Luau source files only.

## Verification

Play-tested in Roblox Studio: AutoBlaster ammo decreased from 30 to 23 and reloaded to 30; Blaster decreased from 10 to 9 and reloaded to 10. The Output console showed no errors.

One reference in BlasterController was corrected so aim centering reads the centering-strength attribute. Current weapons have that setting at 0.
