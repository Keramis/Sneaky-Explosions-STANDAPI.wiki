These are the main script features that will appear in the `Lua Scripts` menu when you run the script.

---

# Lobby features

## Explosion Features
- Everyone explode-suicides
> This makes everyone explode with an explosion that is blamed on them, making it appear as though they have commited suicide.
## Black Plague Crash All
> This will attempt to make everyone's game crash with an invalid model. It takes some time to go through everyone, as it needs to sync and spawn the object multiple times.
## Removes
- Freemode Death All
> This will send script events to everyone that attempts to kill their freemode script (which runs the online freemode) in an attempt to kick them.
- AIO Kick All
> This will send all kick script events that I currently know to everyone in the session, but it takes some time as it goes through multiple iterations.
- Slower, but better AIO
> This will enable another script event iteration for AIO Kick, in ALL and on single players. This will make it a bit slower, but it might work better.
## Other Features/Tools
- Remove Vehicle Godmode for All
> This removes vehicle godmode for every single player, basically setting their vehicle to *can be damaged*
- Teleport Everyone's Vehicles to Ocean
> This will attempt to take control of player's vehicles one-by-one using the `Vehicle Teleporting Load Iterations` and teleport them into the bottom-right corner of the visible ocean on the map.
- Teleport Everyone's Vehicles to Maze Bank
> This will attempt to take control of player's vehicles one-by-one using the `Vehicle Teleporting Load Iterations` and teleport them onto the Maze Bank tower.
- Vehicle Teleporting Load Iterations
> This is how many times you teleport to the vehicle of the player to load said vehicle. Keep in mind that every iteration is **one-tenth** of a second, but the more iterations, the better. Default is set to `20`, which is two seconds and should work well enough.
- Check Entire Lobby for Godmode
> This will check every single connected player for godmode, along with checking for interior and cutscenes to prevent false-flags.

# Weapon Features
## Sticky Bomb Gun
- Improved Stickybomb Gun
> When enabled, marks entities/coordinates that you shoot to be exploded.
- Explode All Stickybombs
> Explodes the entities/coordinates that you have marked.
- Clear Stickybombs
> Clears the list of marked entities/coordinates that you have shot.
## Extinction Gun
- Better Extinction Gun
> When enabled, will mark entities that you shoot for deletion.
- Extinct
> Will delete the entities that you have marked, as well as clear the list, so no invalid handles will attempt to be deleted. **Please do keep in mind that sometimes you will need to walk close to the entity for it to be registered as "deleted".**
- Clear Extinct List
> Clears the entities that you have marked from your to-be-deleted list without deleting them.
## Proximity Mine Gun
- Proximity Mine Gun
> When enabled, will mark coordinates to explode upon any ped (including you) getting near it.
- Enable/Disable Proximity Mines
> When enabled, enables the proximity mines. When disabled, it will not check for and peds until you turn it back on.
- Clear Proximity Mines
> Clears all the marked coordinates that you have shot for proximity mines.
## KillAura
- Kill Aura
> Shoots peds in a radius, configurable with settings.
- Kill Aura Settings
    - Kill Aura Radius
    > The radius (in meters) for the killaura.
    - Blame Killaura nn Me?
    > When enabled, will blame the bullets on you, registering them as your kills. When disabled, will shoot anonymous bullets (no blame).
    - Target Players?
    > When enabled, will target players as well.
    - Target ONLY Players?
    > When enabled, will disable the "target players" option, as that attacks players and peds, but this will only target players. And vice-versa.
    - Delete Vehicles of Peds?
    > When enabled, will delete vehicles of the targeted peds. Will not work on players as to circumvent freeze/teleport detections.
    - Delete Peds After Shooting?
    > When enabled, will delete the ped bodies after shooting them, for a "silent kill" of sorts.
    - Draw Radius of Killaura?
    > When enabled, will draw the radius for the Kill Aura as a transparent red sphere.
    - Draw Peds in Radius
    > When enabled, will draw some text at the top-left of the screen, telling you how many peds are in your radius, as well as the radius.
    - Spawn Test Peds
    > Will spawn a pedestrian on you, if you want to test things on it.
    - Populate the Map
    > Calls a native function `MISC.POPULATE_NOW()` to attempt to populate the map. Not sure if this works, though.
## PvP/PvE Helper
### Silent Aimbot
- Silent Aimbot 2.0
> A configurable silent aimbot. "Silent" meaning that you do not turn your head to shoot.
- Silent Aim Settings
    - Silent Aimbot Damage
    > Sadly not accurate, but it gets the job done. How much damage the bullets of the aimbot will deal.
    - Silent Aimbot Range
    > Range (in meters) for the silent aimbot targetting players/peds.
    - Silent Aimbot FOV
    > FOV (Field-of-View) in which players/peds can be targeted. Useful if trying to look legit.
    - FOV Check
    > Enables/Disables the FOV check, allowing you to hit anywhere on the visible screen.
    - LOS Check
    > Enables/Disables the Line-Of-Sight check. Please do note that this does NOT mean you can wallbang like in earlier versions, but you can shoot behind you.
    - Targetable Hitboxes (will have to select one to get silent aimbot to work)
        - Head
        - Body
        - Pelvis
    - Advanced
        - Set speed (default bullet speed is -1. This only will apply to
        projectile weapons, hitscan weapons will still be hitscan.)
### Vehicle Aimbot
- Helicopter Aimbot
> Points the helicopter (or plane) your are in to the nearest player.
- Modify Missile Speed
> Modifies the `global` variable that accounts for missile speed of vehicles, using the value from `Set Missile Speed`
- Set Missile Speed
> Sets the value for `Modify Missile Speed`
### RPG Aimbot
- RPG Aimbot/Most Vehicles
> Uses settings set by you for an RPG Aimbot. This uses only REGULAR RPG, and can work with some vehicles that shoot rockets, like the buzzard.
- Rocket Settings
    - RPG
    - Homing RPG
    - Oppressor MKII
    - B11 Barrage
    - B11 Regular
    - Chernobog
    - Grenade Launcher
    - Compact EMP Launcher
    - Tear Gas (may not sync)
- RPG Aimbot Settings
    - Enable Javelin Mode
    > When enabled, will fly make the rocket fly up before homing onto the nearest player. It is advised to use "RPG LOS Remove" for this, as this will still use normal RPG Aimbot Line-of-Sight checks without enabling this.
    - RPG Aimbot Radius
    > Set the radius, in meters, for RPG Aimbot.
    - RPG Speed Multiplier
    > Sets the speed for RPG Aimbot. 100 is a good amount. 1 is impossibly slow, and 10 stays just behind oppressor MKIIs.
    - RPG LOS Remove
    > Removes Line-of-Sight checks for RPG Aimbot.
    - RPG Dashcam?
    > Allows you to spectate what RPG Aimbot is doing with the rocket. Advised to use with `Javelin Mode` for epicness.
    - Enable PTFX
    > Enables particles on the rocket, allowing other players to "see" your rocket.
    - Only Target Airborne Targets
    > Only targets people that are in the air.
    - Multi-Target
    > If a missile is targetting a player, then it picks another player to target.
    Works well with B11 Barrage.
    - Target Peds (MULTI-TARGET)
    > Targets pedestrians with Multi-Target. If regular multi-target is selected, it will
    prioritize it over this.
    - PTFX SETTINGS (ADVANCED)
        - PTFX Scale (don't change this, higher values cause lag and don't network)
        - PTFX Name
        - PTFX Dictionary
### Orbital Waypoint
- Orbital Strike Waypoint
> Explodes a waypoint that you have put on the map with blimp and orbital cannon explosions, spawning 20 meters above and going down on it.
- Sneaky Explosion
> Will make the `Orbital Strike Waypoint` not blamed (anonymous explosion).
### Auto Car-Suicide
- Auto Car-Suicide
> Automatically explodes your car when you are in range of another player, suicide-bombing them.
- Car-Suicide Sneaky
> Makes the explosions not blamed on you.
### Legit Rapid-Fire
- Legit Rapid-Fire (fast-switch)
> Quickly switches to grenades and back to your weapon after you shot something. Useful with Sniper, RPG, Grenade Launcher.
- Legit Rapid-Fire Delay (ms)
> Set the delay (in milliseconds) for the switching to and from the grenades.
## Tools
### Smooth TP
- Smooth Teleport
> Teleports you to your selected waypoint with a smooth camera animation.
- Smooth Teleport Frames (v2)
> When enabled, smooth teleport will take you along for the ride, teleporting you (or your car) to the camera every frame.
- Reset Camera
> If something went horribly wrong, use this buttong to disable script camera rendering and destroy the current camera you are using. Works with any camera issues, not just smooth-teleport.
- SmoothTP Settings
    - Speed modifier (x) /10
    > Speed Modifider for smooth-tp, multiplicative. This will divide by 10, as sliders cannot take non-integers
    - Height of cam transition
    > Set the heigh of the camera (in meters) for the transition.
### Draw Features
- Draw Position
> Draws your precise Vector3 position at the top-left of your scren.
- Draw Rotation
> Draws your rotation, from your head, at the top-middle of your screen.
- Draw Entity Pool
> Draws the current rendered entity pool (peds, vehicles, objects, pickups) at the top-left of your screen
- Entity Pool Settings
> Settings for where you want to draw each text for each pool, along with if you want them to be drawn at all
- Text Size (/10)
> The text size for the `Draw Entity Pool` Feature
### Yoink Control
- Yoink Control of All __
> Requests control of the entities that you have selected in a range that you have selected. Keep in mind that this can and will break sessions.
- Yoink Control Settings
    - Range for Yoink
    > Set the range for the request control, in meters.
    - Toggleables, what you want to take control of:
        - Peds
        - Vehicles
        - Objects
        - Pickups
- TP All __ to Yourself
    - Peds
    - Vehicles (some crash risk)
    - Objects (some crash risk)
    - Pickups
- Clear Area
    - Clear Area of Peds
    - Clear Area of Vehicles
    - Clear Area of Objects
    - Clear Area of Pickups
    - Clear ALL Ropes (doesn't sync)
    - Clear Area Range
## Vehicle Options
### Vehicle Tools
- Display Vehicle Rotation and Speed
> Displays your current vehicle's rotation (pitch, roll, yaw) as well as its speed and velocity (scalar vs vector) in the middle of your screen.
- Set Vehicle Always Upside-Down
> Sets your vehicle to always be upside-down, and you can turn it with the `A` and `D` keys. `CTRL` to pitch down. Useful with the oppressor MKII.
- Vehicle Fast Custom-Turn
> Makes your vehicle turn a set amount with the `A` and `D` keys. Useful for tight corners or drifting.
- Vehicle Fast Custom-Turn Scale (/10)
> Sets the speed/scale for `Vehicle Fast Custom-Turn`.
### Unlock Options
- Unlock Vehicle that you Shoot
> Attempts to unlock the vehicle that you shoot. Works on player-owned vehicles.
- Unlock Vehicle that you try to get into
> Attempts to unlock the vehicle that you try to get into. Might not work on player-owned vehicles, as some of them don't even let you try to open the door.
- Turn Car On Instantly
> Turns the car that you are trying to get into instantly, skipping the animation of you putting your keys in and starting it.
### Auto-Features
- Auto-'perf' on getting in a vehicle
> Executes the command `perf` upon you getting into a vehicle, fully upgrading it, performance-wise.
- Auto-'tune' on getting in a vehicle
> Executes the command 'tune' upon you getting into a vehicle, fully upgrading it, appearance-wise.
### Velocity Multiplier
- Velocity Multiplier (BIND TO HOLD)
> While enabled, mutliplies your vehicle velocity by a set amount. Bind this to a keybind, with the `HOLD` option enabled for better performance.
- Velocity Multiplier (Bound to LShift)
> Velocity multiplier bound to Left-Shift for the Left-Shift enjoyers out there.
- Velocity Multiplier Multiplier (/100)
> Value to set which will multiply your velocity. Divide this number by 100, so 120 == 1.20, 110 == 1.10, etc.
### Other Tidbits
- Switch Vehicle Seats
> Switches your seat in your current vehicle. Starts at -1 for driver's seat.
- Small Boost Up
> Boosts your vehicle up, useful for jumps on a bike.
- Up Boost Multiplier
> Multiplier for the `Small Boost Up` feature.
## Spawn Features
### Generate Spawn Features
> Generates the spawn features. This will take a moment as to reduce instability and lag. Will not work if features are being generated or have been generated.
### Peds
- Cleanup all spawned peds
> Deletes all spawned peds
- Ped spawn features are now generated here.
### Objects
- Cleanup all spawned objects
> Deletes all spawned objects
- Object spawn features are now generated here.
### Spawn Frozen?
- Spawn Frozen?
> Spawns the peds or objects frozen in place. No physics will get them to move.
### Spawn Godmode?
- Spawn Godmode?
> Spawns the peds or objects in godmode, making them unkillable and indestructible.
## Helpers
### Mission Helpers
- Teleport safe codes
> Teleports the safe codes from the Agency missions (like from the strip club and
tequila-la).
- Drone ESP
> Still in development. Draws lines to nearby drones, for easier PvP.
- Teleport to G's Cache
> Teleports the player to G's cache, if it is near you, making it easier to find.
- Teleport to Delivery Schedule
> Teleports the player to the Delivery Schedule that is used for missions, such as the Acid Lab resupply missions.
- Teleport to Nearest Fuse
> Teleports the player to the nearest fuse object; useful for missions where it is needed (such as the Avon Hertz missions).
### Custom Entity ESP

### Custom Entity Teleportation
- Teleport to ped hash...
> Teleports the player to the nearest ped matching the hash, if it finds one that is rendered.
- Teleport to object hash...
> Teleports the player to the nearest object matching the has, if it finds one that is rendered.
### Settings
- Model Hash vs Model Name
> Off (default): Input model hashes (integers) for teleportation. On: Input model names for teleportation.
----

# Settings
## Invisible Explosion
- Invisible Explosion
> Makes explosions invisible throughout the script.
## Audible Explosion
- Audible Explosion
> Makes explosions audible throughout the script.
## Enable/Disable Notifications.
- Enable/Disable Notifications
> Enables/Disables notifications throughout the script that toast useful information, but can get annoying.