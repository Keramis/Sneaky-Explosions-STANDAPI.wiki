## These are the main script features that will appear in the `Lua Scripts` menu when you run the script.

---

### Lobby features
- Explosion Features
    - Everyone explode-suicides
    > This makes everyone explode with an explosion that is blamed on them, making it appear as though they have commited suicide.
- Black Plague Crash All
> This will attempt to make everyone's game crash with an invalid model. It takes some time to go through everyone, as it needs to sync and spawn the object multiple times.
- Removes
    - Freemode Death All
    > This will send script events to everyone that attempts to kill their freemode script (which runs the online freemode) in an attempt to kick them.
    - AIO Kick All
    > This will send all kick script events that I currently know to everyone in the session, but it takes some time as it goes through multiple iterations.
    - Slower, but better AIO
    > This will enable another script event iteration for AIO Kick, in ALL and on single players. This will make it a bit slower, but it might work better.
- Other Features/Tools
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

### Weapon Features
- Sticky Bomb Gun
    - Improved Stickybomb Gun
    > When enabled, marks entities/coordinates that you shoot to be exploded.
    - Explode All Stickybombs
    > Explodes the entities/coordinates that you have marked.
    - Clear Stickybombs
    > Clears the list of marked entities/coordinates that you have shot.
- Extinction Gun
    - Better Extinction Gun
    > When enabled, will mark entities that you shoot for deletion.
    - Extinct
    > Will delete the entities that you have marked, as well as clear the list, so no invalid handles will attempt to be deleted. **Please do keep in mind that sometimes you will need to walk close to the entity for it to be registered as "deleted".**
    - Clear Extinct List
    > Clears the entities that you have marked from your to-be-deleted list without deleting them.
- Proximity Mine Gun
    - Proximity Mine Gun
    > When enabled, will mark coordinates to explode upon any ped (including you) getting near it.
    - Enable/Disable Proximity Mines
    > When enabled, enables the proximity mines. When disabled, it will not check for and peds until you turn it back on.
    - Clear Proximity Mines
    > Clears all the marked coordinates that you have shot for proximity mines.
- KillAura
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
- PvP/PvE Helper
    - Silent Aimbot
        - Silent Aimbot
        > A configurable silent aimbot. "Silent" meaning that you do not turn your head to shoot.
        - Silent Aim Settings
            - Silent Aimbot Damage
            > Sadly not accurate, but it gets the job done. How much damage the bullets of the aimbot will deal.
            - Silent Aimbot Range
            > Range (in meters) for the silent aimbot targetting players/peds.
            - Silent Aimbot FOV
            > FOV (Field-of-View) in which players/peds can be targeted. Useful if trying to look legit.
            - Vehicle Mode
            > Removes line-of-sight checks. Done to make silent aim work for vehicles. Please do note that the FOV is taken FROM THE VEHICLE, NOT FROM WHERE YOU ARE FACING.
            - Legit Silent-Aim
            > If you have Line-of-Sight, attempts to shoot a bullet from you to the player. Doesn't always work if they're moving too fast.
            - Vehicle-Head Check
            > Will check if the selected player is in a vehicle. If they are in a vehicle, and HEAD isn't selected, will target their head automatically to increase chances of killing.
            - Target ONLY NPCs
            > Toggle this to ONLY silent aimbot NPCs. Toggle off for ONLY players.
            - Targetable Hitboxes (will have to select one to get silent aimbot to work)
                - Head
                - Body
                - Pelvis
                - Toe
                - Hand
    - Vehicle Aimbot
        - Helicopter Aimbot
        > Points the helicopter (or plane) your are in to the nearest player.
        - Modify Missile Speed
        > Modifies the `global` variable that accounts for missile speed of vehicles, using the value from `Set Missile Speed`
        - Set Missile Speed
        > Sets the value for `Modify Missile Speed`
    - RPG Aimbot
        - RPG Aimbot/Most Vehicles
        > Uses settings set by you for an RPG Aimbot. This uses only REGULAR RPG, and can work with some vehicles that shoot rockets, like the buzzard.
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
    - Orbital Waypoint
        - Orbital Strike Waypoint
        > Explodes a waypoint that you have put on the map with blimp and orbital cannon explosions, spawning 20 meters above and going down on it.
        - Sneaky Explosion
        > Will make the `Orbital Strike Waypoint` not blamed (anonymous explosion).