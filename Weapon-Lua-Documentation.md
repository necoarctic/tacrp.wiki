# Overview

This article lists all the fields in a TacRP weapon's Lua file, what their purpose is, and what values should be used. The overview uses the AK-47 (`tacrp_ex_ak47.lua`) as an example file. When making a new gun, you should copy the Lua file from the most similar existing gun and change its values.

While no high-level programming knowledge should be required, for expediency’s sake, this document assumes some foreknowledge of how Lua is formatted and terms related to the Source Engine. If you don’t recognize a term or don’t understand Lua formatting, you can reference the Valve Developer Community website or the Garry’s Mod Wiki.

# General

- When defining fields for assets like the viewmodel or sounds, be aware of the path format. Model fields require that the path start with `models/` but sound fields do not require that the path start with `sound/`.

- Every stat string will start with the `SWEP.` prefix, indicating that this is a weapon statistic. If you delve into making attachments or entities you will notice they use a similar prefix convention; `ATT.` and `ENT.` respectively.
For the sake of simplicity, this prefix is ommitted from stat labels when discussing them in this article.

- Stat fields are always case-sensitive unless otherwise noted. If something doesn't seem to be working, check your capitalization.

- All values relating to distance are measured in Hammer Units (hU), Source's internal measurement system. Speed stats (relating to player movement speed) are measured in Hammer Units per Second (hU/s). For reference, one Hammer Unit equals about one inch, or 2.54 centimeters.

- Any stat suffixed with `_mult` are multipliers, meaning they take a base stat and modify it by multiplying it by their value. The written decimal value can be thought of as a percentage; `1` = 100%, `0.75` = 75%, etc.

- Stats that contain `Pos` (position) or `Ang` (angle) suffixes define the on-screen position of the viewmodel during various actions, denoted as offsets from the viewmodel's origin. The origin is the natural position of the model, given its animations.
Positions use vectors ( `Vector(x, y, z)` ) and angle stats, naturally, use angles ( `Angle(x, y, z)` ). Vectors are measured in hU and angles in degrees of rotation.

# Boilerplate

```lua
AddCSLuaFile()

SWEP.Base = "tacrp_base"
SWEP.Spawnable = true
SWEP.AdminOnly = false -- Optional
```

`AddCSLuaFile()` should always be included. This sends the Lua file to clients.

`Base` determines what weapon base the weapon is using. This should always be `"tacrp_base"` for firearms or `"tacrp_base_melee"` for melee weapons.

`Spawnable` Determines if the weapon is visible in the spawnmenu in Sandbox. If `false`, the weapon is hidden and can only be spawned via admin commands.

`AdminOnly` makes the weapon weapon only spawnable by admins (if `Spawnable` is true).

# Name and Categorization

```lua
SWEP.PrintName = "FB Beryl 96"
SWEP.AbbrevName = "Beryl 96"
SWEP.Category = "Tactical RP"

SWEP.SubCatTier = "4Consumer"
SWEP.SubCatType = "4Assault Rifle"
```

`PrintName` is the "full" name of the weapon, shown in the spawnmenu and on the weapon.

> Tangent on weapon naming conventions:
> - The name should fit in the spawnmenu icon (approximately 18 characters).
> - Include the manufacturer whenever possible. Can omit for weapons that had many manufacturers, like Soviet or WW2 weaponry.
> - If the weapon's name is only by model, include the word "Model". (e.g. SW Model 500 instead of SW 500).
> - Omit ampersands (&) on manufacturers like H&K or S&W (e.g. HK MP5A3 instead of H&K MP5A3).
> - Omit double quotes, except for nicknames on Exotic weapons (e.g. PP-9 Klin instead of PP-9 "Klin")

`AbbrevName` is a shortened name of the weapon. This is used in TTT and other places where a full name would not fit.

`Category` determines the spawnmenu category the weapon goes to. By convention, this should be `Tactical RP` for regular guns, `Tactical RP (Extra)` for melees, grenades, special weapons and launchers, and `Tactical RP (Bonus)` for exotic weapons or anything that wouldn't fit elsewhere.

`SubCatTier` determines the weapon's "tier", visible to players when using "Tiered" balance mode. This value has no tangible effect but should correlate to the performance of the weapons. Valid tiers are:
- 0Exotic
- 1Elite
- 2Operator
- 3Security
- 4Consumer
- 5Value

`SubCatType` determines the weapon's sub-category in the spawnmenu. Valid subcategories are:
- 1Pistol
- 2Magnum Pistol
- 3Machine Pistol
- 3Akimbo
- 3Submachine Gun
- 4Assault Rifle
- 5Machine Gun
- 5Shotgun
- 5Sporter
- 5Battle Rifle
- 6Marksman Rifle
- 7Sniper Rifle
- 8Bladed Melee
- 8Blunt Melee
- 9Equipment
- 9Throwable
- 6Launcher
- 7Special Weapon
- 9Special

> These values must be entered as they are seen here, verbatim. The preceding number is used for menu sorting and will not be visible ingame. (e.g.: "4Assault Rifle" will be rendered as just "Assault Rifle.")
>
> You do not need to change the strings in the Lua files to translate them. Use the localization system instead, which translates these strings in game.

# Description and Trivia

```lua
SWEP.Description = "Easy to handle rifle with low fire rate and recoil."
SWEP.Description_Quote = "Despite its looks, it is not an AK."

SWEP.Trivia_Caliber = "5.56x45mm"
SWEP.Trivia_Manufacturer = "FB \"Łucznik\" Radom"
SWEP.Trivia_Year = "1997"

SWEP.Faction = TacRP.FACTION_MILITIA
SWEP.Credits = "Assets: Tactical Intervention"
```

`Description` is shown in the spawnmenu tooltip and customization menu. Try and keep it succint so it fits within its box and doesnt overlap with the weapon's quote, should it have one. The box has 4 lines and line is roughly 64 characters long, though this can vary depending on how text wraps around. A general rule of thumb is to use at most 3 lines if the weapon has a description quote.

`Description_Quote` is an optional quote on the bottom of the description box, shown in italics. The text will shrink a bit, giving this a longer line length than the description, but it will still overlap if too long.

> By convention, quotes come from movies, TV, video games or any media that prominently features the weapon. In lieu of this, a phrase that is heavily associated with the gun or some witty quip about it will do.

`Trivia_Caliber`, `Trivia_Manufacturer`, and `Trivia_Year` are all flavor text that appear in the "Trivia" tab.

> By convention, calibers should be listed by their most common designations (e.g.: "9x19mm" as opposed to "9mm Luger") and omit certain terms from said designations (e.g.: "5.56x45mm" instead of "5.56x45mm NATO").
>
> If a weapon has multiple manufacturers, pick the one that is most recognizable and use it's most up-to-date name. e.g.: "Kalashnikov Concern" for AK rifles.
>
> For year, use the earliest production date of the weapon as a whole, even if the specific model depicted in game is from a later date (e.g.: A modern M1911 would still have it's year listed as 1911). This convention is sometimes ignored if the particular model is a significant enough deviation from the original weapon.

`Faction` is flavor text and should be set to one of the following values exactly (no double quotes):
- `TacRP.FACTION_COALITION`: Coalition, or CS Counter-Terrorists
- `TacRP.FACTION_MILITIA`: Militia, or CS Terrorists
- `TacRP.FACTION_NEUTRAL`: Non-aligned 

> This label can be very arbitrary.

`Credits` is used to give credits to the source of the assets used for the weapon.

> Typically, the credits are given for Model, Texture, Sound and Animation, but any string can go here.

# Model and Slot

```lua
SWEP.ViewModel = "models/weapons/tacint/v_ak47.mdl"
SWEP.WorldModel = "models/weapons/tacint/w_ak47.mdl"

SWEP.Slot = 2
SWEP.SlotAlt = 3
```

`ViewModel` and `WorldModel` are the models used in first person and third person respectively.

`Slot` determines which slot the weapon occupies in the inventory, starting from 0 (`Slot = 0` puts it in the same slot as the Physics Gun).

> By convention, Melees = 0, Secondaries = 1 (goes on your thigh), and Primaries = 2 (goes on your back). This is intended to work with slot limits, so someone carrying an RPG-7 cannot also carry a primary weapon.

`SlotAlt` determines the slot used when HL2-style slots are enabled.

> For SlotAlt conventions, SMGs/Assault Rifles = 2, Shotguns/Snipers = 3, Launchers = 4.

# Balance Modes
```lua
SWEP.BalanceStats = {
    [TacRP.BALANCE_SBOX] = {
        Damage_Max = 25,
        Damage_Min = 15,

        RecoilSpreadPenalty = 0.0015,
        RecoilKick = 2,
    },
    [TacRP.BALANCE_TTT] = {
        Damage_Max = 16,
        Damage_Min = 12,
        Range_Min = 400,
        Range_Max = 1800,
        RPM = 600,

        RecoilSpreadPenalty = 0.0025,

        BodyDamageMultipliers = {
            [HITGROUP_HEAD] = 2.5,
            [HITGROUP_CHEST] = 1.25,
            [HITGROUP_STOMACH] = 1,
            [HITGROUP_LEFTARM] = 0.9,
            [HITGROUP_RIGHTARM] = 0.9,
            [HITGROUP_LEFTLEG] = 0.75,
            [HITGROUP_RIGHTLEG] = 0.75,
            [HITGROUP_GEAR] = 0.9
        },
    }
}

SWEP.TTTReplace = TacRP.TTTReplacePreset.AssaultRifle
```

Weapons' stats in the Lua file correlate to their Tiered stats. When a different balance mode is enabled (Untiered or TTT), stats from this table will override the ones in the Lua file.
> Stat fields must be written in this table *exactly* as they are written in the main body, with the caveat that the `SWEP.` prefix be removed.

>Tangent on balance considerations:
>
>TacRP's tier system is intended to help the weapon base function in different gameplay environments. Tiered is made for gamemodes with an economy system (e.g. DarkRP), TTT is for TTT, and Untiered is for most other modes.
>
>In Tiered balance, lower tier weapons tend to have slightly worse performance than higher tier weapons. This increases the overall time-to-kill, which is preferable in roleplay gamemodes.
>
>Only some Value tier weapons have innate jam chance, generally reserved to junk/antique guns. If a gun has a jam chance, it is typically reduced significantly (but not removed) in other balance modes. Also remember to add bolt_jammable to the bolt attachment categories.
>
>Untiered weapons have around the lethality of Operator grade weapons. Generally, Operator grade weapons are not modified in Untiered balance, lower tier weapons gets buffed, and higher tier weapons get nerfed.
>
>TTT balance reduces all weapons' damage significantly to match vanilla TTT weapons in terms of lethality. This usually means also reducing the firerate of the weapons.
>
>An additional quirk of Untiered/TTT balance is that Marksman Rifles and Sniper Rifles have reverse damage ramping (close range does less damage).

`TTTReplace` determines what TTT weapon spawns the weapon will replace. This is a table with the key being the TTT weapon class and value being relative weight. In most cases, you can just pick a value from this preset table:
```lua
TacRP.TTTReplacePreset = {
    ["Pistol"] = {["weapon_zm_pistol"] = 1},
    ["Magnum"] = {["weapon_zm_revolver"] = 1},
    ["MachinePistol"] = {["weapon_ttt_glock"] = 1},
    ["SMG"] = {["weapon_ttt_m16"] = 1, ["weapon_zm_mac10"] = 0.5},
    ["AssaultRifle"] = {["weapon_ttt_m16"] = 0.5, ["weapon_zm_mac10"] = 1},
    ["BattleRifle"] = {["weapon_ttt_m16"] = 1, ["weapon_zm_mac10"] = 1},
    ["MarksmanRifle"] = {["weapon_zm_mac10"] = 0.5, ["weapon_zm_rifle"] = 1},
    ["Shotgun"] = {["weapon_zm_shotgun"] = 1},
    ["AutoShotgun"] = {["weapon_zm_shotgun"] = 0.5},
    ["MachineGun"] = {["weapon_zm_sledge"] = 1},
    ["SniperRifle"] = {["weapon_zm_rifle"] = 1},
}
```

# Ballistics
```lua
SWEP.Damage_Max = 20
SWEP.Damage_Min = 12
SWEP.Range_Min = 1000
SWEP.Range_Max = 3000
SWEP.Penetration = 7
SWEP.ArmorPenetration = 0.725

SWEP.BodyDamageMultipliers = {
    [HITGROUP_HEAD] = 5,
    [HITGROUP_CHEST] = 1,
    [HITGROUP_STOMACH] = 1.25,
    [HITGROUP_LEFTARM] = 1,
    [HITGROUP_RIGHTARM] = 1,
    [HITGROUP_LEFTLEG] = 0.85,
    [HITGROUP_RIGHTLEG] = 0.85,
    [HITGROUP_GEAR] = 0.9
}

SWEP.MuzzleVelocity = 25000
```

`Damage_Max` and `Damage_Min` are the maximum and minimum base damage, respectively.
>This is the damage dealt *before* hitgroup multipliers and the armor penetration value are applied.

`Range_Min` is the range at which the weapon's damage will begin to drop off. Up until this range, the weapon will always deal its maximum damage.

`Range_Max` is the range at which the weapon's damage will have fully dropped off to its minimum damage.
>The difference between the minimum and maximum ranges determines the severity of damage dropoff.

`Penetration` is how far into a solid surface the bullet will penetrate. This value correlates to the "metal" surface type.

`Armor_Penetration` determines how effective the weapon is at shredding armor. 
>At a value of 0, armor will block 33% of incoming damage. At a value of 1, armor is completely ignored.

`BodyDamageMultipliers` determine how much incoming damage to a specific body part is multiplied.
>For example, a value of 5 for the Head hitgroup means that headshots deal five times the base damage.

>Final damage output is essentially `(Base Damage * Hitgroup Multiplier) * Armor Protection%`

`MuzzleVelocity` is the speed, in hU/s, at which bullets fly when physical bullets are enabled.
>Physbullets will still have a hitscan trace up to a certain range. The higher the muzzle velocity, the longer this trace.

# Miscellaneous Shooting
```lua
SWEP.Firemodes = {
    2,
    1
}

SWEP.RPM = 600

SWEP.Spread = 0.003

SWEP.ShootTimeMult = 0.5

SWEP.RecoilResetInstant = false
SWEP.RecoilPerShot = 1
SWEP.RecoilMaximum = 11
SWEP.RecoilResetTime = 0 
SWEP.RecoilDissipationRate = 44
SWEP.RecoilFirstShotMult = 1

SWEP.RecoilVisualKick = 0.75

SWEP.RecoilKick = 4
SWEP.RecoilStability = 0.35

SWEP.RecoilSpreadPenalty = 0.0018
SWEP.HipFireSpreadPenalty = 0.025
```
`Firemodes` are the weapon's available firing modes (semi, full auto, burst, etc.). Valid firemode values are:
- 1 = Semi-automatic
- 2 = Fully-automatic
- -X = Burst-fire.
>Any negative number can be used for burst, with the absolute value being the number of shots fired. e.g.: `-3` will yield a three-round burst.
>If the weapon only has one fire mode, this attribute should be written as `Firemode` (singular) and does not need to be formatted as a table.
>The order in which multiple modes are listed will be the order in which they are indexed when switching. In this case, `2` being above `1` means that full-auto will be the default fire mode.

>Manual-action weapons, such as pump-action shotguns or bolt-action rifles are actually semi-automatic with a low rate of fire.
>Try and line up the rate of fire to the animation of the weapon being pumped/bolted or use the 'ShootTimeMult' stat discussed further down if you want to target a specific rate of fire.
>`FiremodeName` can be used to display a custom name for a fire mode, such as "pump-action".

`RunawayBurst` (not seen here) determines whether or not a burst can be interrupted. If true, the weapon will fire the full number of shots in a burst even if the trigger is released partway through one.

`PostBurstDelay` (not seen here) is the amount of time, in seconds, after a burst before another one can be fired. This will only affect the burst-fire mode.

`RPM` is the weapon's rate of fire, in rounds per minute. 
>This value can be modified per fire mode with `RPMMultBurst` and `RPMMultSemi` respectively.

>Weapons use RPM to determine how quickly after a shot that a new action, such as melee bashing or reloading, can be performed.

>Tangent on the concept of bloom
> > "Bloom" refers to penalties applied to a weapon's shooting stats that are accumulated over the course of a "burst."
> > In this case, "burst" is not referring to burst-fire but the period of time from when the player pulls the trigger to when it is released or the weapon otherwise stops firing.
> >
> >Bloom is accumulated during a burst and will begin to dissipate when the burst ends. 
> >Each shot in a burst will add however many "units" of bloom are defined by `RecoilPerShot` until the maximum bloom value is reached.
> >The value of each unit is determined by `RecoilSpreadPenalty`.
> >
> >By default, TacRP's burst affects the weapon's spread, meaning worse spread over the course of longer bursts.
> >When the alternate bloom mode is enabled, bloom instead affects recoil kick, meaning the player's point of aim moves more dramatically over longer bursts.
> >
> >The distinction of "bloom" is necessary to keep in mind as this is what the "recoil" and "spread" stats below are *actually* affecting, despite what they're named. 

`Spread` determines the base spread value of the weapon, in radians. 
>This is the spread angle when stationary, sighted and with no bloom.

`ShootTimeMult` scales the speed of the firing animation. Mostly used to line up an animation to the rate of fire or sound effects (as pumping/bolting sounds are sometimes part of the firing sound itself).

`RecoilResetInstant` if set to true, the bloom reset timer will start running the moment a burst ends. If false, the timer will start on the next valid firing interval.
>This is only really noticable on weapons with a low rate of fire. e.g.: If a weapon has an RPM of `1`, the timer will not begin until a full minute after the end of a burst as that would be the next valid firing interval.

`RecoilPerShot` determines how many units of bloom are added with every shot.

`RecoilMaximum` is the maximum units of bloom that can be accumulated.

`RecoilResetTime` is the amount of time, in seconds, before which bloom will begin to dissipate.

`RecoilDissipationRate` is the speed at which bloom dissipates. Higher values yield faster dissipation.

`RecoilFirstShotMult` will multiply the bloom of the first shot in a burst by this this amount. The "first shot" is any shot taken when there is no accumulated bloom or bloom is currently dissipating.

`RecoilVisualKick` is the amount of screen movement experienced when firing the weapon. This is a purely visual effect and does not move your point of aim.

`RecoilKick` determines how much the point of aim is moved or "kicked" with each shot.

`RecoilStability` determines the amount of horizontal recoil a weapon has. A value of 1 will eliminate all horizontal recoil.

`RecoilSpreadPenalty` determines the value of a single unit of bloom in radians.
>`RecoilAltMultiplier` can be used to modify this value when using alternate bloom.

`HipfireSpreadPenalty` determines the additional amount of spread, in radians, added to a unit of bloom when in hipfire.

# Handling
```lua
SWEP.MoveSpeedMult = 0.925
SWEP.ShootingSpeedMult = 0.85
SWEP.SightedSpeedMult = 0.65

SWEP.ReloadSpeedMult = 0.5

SWEP.AimDownSightsTime = 0.35
SWEP.SprintToFireTime = 0.38

SWEP.Sway = 1
SWEP.ScopedSway = 0.175

SWEP.FreeAimMaxAngle = 4.5
```
>All multipliers are additive and stack on top of each other unless otherwise noted.

`MoveSpeedMult` determines the speed penalty when the weapon is deployed. 

`ShootingSpeedMult` determines the speed penalty added when firing the weapon.

`SightedSpeedMult` determines the speed penalty added when aiming the weapon. 
>This penalty will not stack on top of the reload speed penalty (applicable if `Allow Aiming while Reloading` is enabled).

`ReloadSpeedMult` determines the speed penalty added when reloading the weapon.

`AimDownSightsTime` determines the amount of time, in seconds, it takes to fully enter and exit the weapon's sights.
>The hipfire spread penalty is not eliminated until the sights state has been fully entered.

`SprintToFireTime` determines the amount of time, in seconds, it takes to for the weapon to fully enter and exit the sprinting state.
>The weapon cannot fire until the sprinting state has been fully exited.

`Sway` determines the amount of sway applied to the weapon. Sway offsets the point of aim and is ignored when holding your breath in sights.

`ScopedSway` determines the amount by which sway is multiplied when aiming.

`FreeAimMaxAngle` determines the maximum angle of free aim offset a weapon can achieve.
>Free aim is a mechanic where a weapon's point of aim will move off-center when looking around in hipfire. The range of free aim can be anywhere within a 360-degree cone with a radius of the above defined angle.

# Hold Types and Positions
```lua
SWEP.HoldType = "ar2"
SWEP.HoldTypeSprint = "passive"
SWEP.HoldTypeBlindFire = false

SWEP.GestureShoot = ACT_HL2MP_GESTURE_RANGE_ATTACK_AR2
SWEP.GestureReload = ACT_HL2MP_GESTURE_RELOAD_SMG1

SWEP.PassiveAng = Angle(0, 0, 0)
SWEP.PassivePos = Vector(0, -2, -4)

SWEP.BlindFireAng = Angle(0, 5, 0)
SWEP.BlindFirePos = Vector(3, -2, -5)

SWEP.SprintAng = Angle(30, -15, 0)
SWEP.SprintPos = Vector(5, 0, -2)

SWEP.SightAng = Angle(0.05, 0, 0)
SWEP.SightPos = Vector(-4.66, -7.5, -2.9)

SWEP.CorrectivePos = Vector(0, 0, -0.05)
SWEP.CorrectiveAng = Angle(0.75, 0.7, 0)

SWEP.HolsterVisible = true
SWEP.HolsterSlot = TacRP.HOLSTER_SLOT_BACK
SWEP.HolsterPos = Vector(5, -2, -6)
SWEP.HolsterAng = Angle(0, 0, 0)
```

`HoldType` determines the holdtype, or pose, used by playermodels in third person when holding this weapon.

`HoldTypeSprint` is the same as above, but will be used when sprinting. 
> Typically, this is set to `none` for handguns and `passive` for long guns.

`HoldTypeBlindFire` alters the default holdtype when in blindfire. Set to false to use the default holdtype.

`GestureShoot` determines the gesture used when firing.

`GestureReload` is the same as above, but will be used when reloading.

`PassivePos` and `PassiveAng` determine the position of the weapon in hipfire. This is the general on-screen position of the weapon.

`BlindFirePos` and `BlindFireAng` determine the position of the weapon when blindfiring up. The additional `BlindFireLeftPos`/`BlindFireLeftAng` and `BlindFireRightPos`/`BlindFireRightAng` stats (both not seen here), determine the position of the weapon when blindfiring left and right, respectively.
>If no position and angle are defined for blindfire, the weapon will use the default values defined in the base.

`Sprint` is used when sprinting. This position will also be used whenever the weapon is lowered, such as when the safety is engaged.

`Sight` is used when the weapon is aimed. This position should line up with ironsights.
>To help with positioning, enable developer mode (`developer 1` in console) to display the debug crosshair, which shows the true point of aim.

`Corrective` is used to tweak the `Sight` position when using holographic optics, such as the Red Dot or EoTech. Use if the weapon's model is positioned incorrectly when using holosights.

``CustomizePos`` and ``CustomizeAng`` (both not seen here) determine the position of the weapon when the customize menu is open.
>Like blindfire, this will fall back to a default set of values if this isn't defined.

`HolsterVisible` determines if the weapon will be visible on the player's body when holstered.

`HolsterSlot` is where on the player the weapon will be displayed when holstered. Use `TacRP.HOLSTER_SLOT_BACK` to place on the player's back and `TacRP.HOLSTER_SLOT_PISTOL` to place on the leg.

`HolsterPos` and `HolsterAng` offset the holstered weapon from the default position.


>For a list of valid holdtypes, see here: `https://wiki.facepunch.com/gmod/Hold_Types`
>
>For a list of valid gestures, see here: `https://wiki.facepunch.com/gmod/Enums/ACT`

# Ammo and Reload
```lua
SWEP.ClipSize = 30 
SWEP.Ammo = "smg1" 

SWEP.ReloadTimeMult = 1 
SWEP.DropMagazineModel = "models/weapons/tacint/magazines/ak47.mdl" 
SWEP.DropMagazineImpact = "metal"

SWEP.ReloadUpInTime = 1.65
SWEP.DropMagazineTime = 0.65
```

`ClipSize` determines the default magazine size of the weapon.

`Ammo` determines the ammotype the weapon will use. Commonly used ammotypes are:
- `pistol` for pistol ammo. Used for pistols, SMGs and any other pistol-caliber weapon.
- `357` for magnum ammo. Used for magnum pistols and sniper rifles.
- `smg1` for SMG ammo. Used for assault rifles and other "medium" caliber weapons.
- `buckshot` for shotgun ammo.
- `AR2` for pulse rifle ammo. Used for battle rifles, some marksman rifles and other "heavy" caliber weapons.
- `SMG1_Grenade` for SMG grenades. Used for grenade launchers like the M320.
- `RPG_Round` for rockets. Used for rocket launchers like the RPG-7.

`Ammo_Expanded` (not seen here) determines the type of ammo the weapon will use when TacRP's expanded ammo is enabled. If not defined, the weapon's ammotype wont change. Valid expanded ammotypes are:
- ti_pistol_light
- ti_pistol_heavy
- ti_pdw
- ti_rifle
- ti_sniper

`ReloadTimeMult` determines the speed of the reload. This is done by multiplying the reload animation by this value.

`DropMagazineModel` determines the model for the magazine that is dropped when reloading. Set to `false` to disable mag dropping.

`DropMagazineImpact` determines the sound the dropped magazine makes when hitting the ground. Valid sounds are:
- `metal` for metal magazines.
- `plastic` for plastic magazines.
- `pistol` for pistol or other wise small magazines.

`ReloadUpInTime` determines how long it takes for the weapon's mag to be replenished with ammo once the reload is initiated, regardless of the animation's length.
>After the magazine has been replenished, the reloading state cannot be cancelled.

`DropMagazineTime` determines how long it takes the dropped magazine model to be spawned once the reload is initiated.


>For a list of default ammotypes, see here: `https://wiki.facepunch.com/gmod/Default_Ammo_Types`

# Sounds
```lua
local path = "tacrp/weapons/ak47/ak47_"

SWEP.Sound_Shoot = "^" .. path .. "fire-1.wav"

SWEP.Sound_Shoot_Silenced = path .. "fire_silenced-1.wav"

SWEP.Vol_Shoot = 120
SWEP.ShootPitchVariance = 2.5

local function addsound(name, spath)
    sound.Add({
        name = name,
        channel = 16,
        volume = 1.0,
        sound = spath
    })
end

addsound("tacint_ak47.remove_clip", path .. "remove_clip.wav")
addsound("tacint_ak47.insert_clip", path .. "insert_clip.wav")
addsound("tacint_ak47.boltaction", path .. "boltaction.wav")
addsound("tacint_ak47.Buttstock_Back", path .. "buttstock_back.wav")
```

`Sound_Shoot` determines the sound when firing the weapon unsuppressed.

`Sound_Shoot_Silenced` is the same as above, but used when suppressed.

`Vol_Shoot` determines the weapon's firing volume, which affects how far away it can be heard.

`ShootPitchVariance` determines by how much the sound will be randomly pitched up or down on each shot. The value is the range of pitch shifting.

The ``addsound`` lines correspond to sounds that play as QC events during animations. QC functions are beyond the scope of this guide, but in brief, the names of these sounds should be exactly the same as they are in the weapon's QC script, and reference the correct sound file.

# Effects
```lua
// The QC attachment for the muzzle flash effect.
SWEP.QCA_Muzzle = 1
// The QC attachment for the shell ejection effect.
SWEP.QCA_Eject = 2

SWEP.MuzzleEffect = "muzzleflash_ak47"

SWEP.EjectEffect = 2
```

`QCA_Muzzle` defines the QC attachment point to use for the muzzle flash effect. ``QCA_Eject`` is the same, but for the shell ejection effect. 

``MuzzleEffect`` determines what particle effect is used for the weapon's muzzle flash. Valid effects are:
- muzzleflash_smg
- muzzleflash_smg_bizon
- muzzleflash_shotgun
- muzzleflash_slug
- muzzleflash_slug_flame
- muzzleflash_pistol
- muzzleflash_pistol_cleric
- muzzleflash_pistol_deagle
- muzzleflash_suppressed
- muzzleflash_mp5
- muzzleflash_MINIMI
- muzzleflash_m79
- muzzleflash_m14
- muzzleflash_ak47
- muzzleflash_ak74
- muzzleflash_m82_tacrp
- muzzleflash_m82_rico
- muzzleflash_m3
- muzzleflash_1
- muzzleflash_3
- muzzleflash_4
- muzzleflash_5
- muzzleflash_6
>These are all effects that are included in the base's vanilla .pcf file. If you are handy with the Source particle editor or include a custom .pcf in your addon, you can reference other effects.

``EjectEffect`` determines what type of shell the weapon ejects. Valid effects are:
- `1` for pistol casings.
- `2` for rifle casings.
- `3` for shotgun shells.
>Custom eject effects can be defined in Lua

# Animations
```lua
SWEP.AnimationTranslationTable = {
    ["fire_iron"] = "fire1_M",
    ["deploy"] = "deploy",
    ["fire1"] = "fire1_M",
    ["fire2"] = "fire2_M",
    ["fire3"] = "fire3_M",
    ["fire4"] = "fire4_M",
    ["fire5"] = {"fire5_M", "fire5_L", "fire5_R"},
    ["melee"] = {"melee1", "melee2"},
    ["jam"] = "mid_reload"
}


SWEP.ProceduralIronFire = {
    vm_pos = Vector(0, -0.4, -0.3),
    vm_ang = Angle(0, 0.5, 0),
    t = 0.2,
    tmax = 0.2,
    bones = {
        {
            bone = "ValveBiped.bolt",
            pos = Vector(0, 0, -3),
            t0 = 0.01,
            t1 = 0.15,
        },
    },
}
```

# Attachments
```lua
SWEP.AttachmentElements = {
    ["foldstock"] = {
        BGs_VM = {
            {1, 1}
        },
        BGs_WM = {
            {1, 1}
        }
    },
    ["tactical"] = {
        BGs_VM = {
            {2, 1}
        },
    },
}

SWEP.NoRMR = true // Set this to true if the RMR sight’s picture is blocked in some fashion.

SWEP.Attachments = {
    [1] = {
        PrintName = "Optic",
        Category = {"optic_cqb", "optic_medium", "optic_sniper"},
        Bone = "ValveBiped.AK47_rootbone",
        WMBone = "Box01",
        InstalledElements = {"tactical"},
        AttachSound = "tacrp/weapons/optic_on.wav",
        DetachSound = "tacrp/weapons/optic_off.wav",
        VMScale = 0.75,
        Pos_VM = Vector(-5.15, 0.15, 4),
        Ang_VM = Angle(90, 0, 0),
        Pos_WM = Vector(0, 3, 0.5),
        Ang_WM = Angle(0, -90, 0),
    },
    [2] = {
        PrintName = "Muzzle",
        Category = {"silencer", "muzz_ak"},
        Bone = "ValveBiped.AK47_rootbone",
        WMBone = "Box01",
        AttachSound = "tacrp/weapons/silencer_on.wav",
        DetachSound = "tacrp/weapons/silencer_off.wav",
        Pos_VM = Vector(-3.2, 0.075, 27.6),
        Pos_WM = Vector(0, 28, -1.75),
        Ang_VM = Angle(90, 0, 0),
        Ang_WM = Angle(0, -90, 0),
    },
    [3] = {
        PrintName = "Tactical",
        Category = {"tactical", "tactical_zoom", "tactical_ebullet"},
        Bone = "ValveBiped.AK47_rootbone",
        WMBone = "Box01",
        AttachSound = "tacrp/weapons/flashlight_on.wav",
        DetachSound = "tacrp/weapons/flashlight_off.wav",
        Pos_VM = Vector(-3.25, -0.1, 19),
        Pos_WM = Vector(0, 19, -2),
        Ang_VM = Angle(90, 0, -90),
        Ang_WM = Angle(0, -90, 180),
    },
    [4] = {
        PrintName = "Accessory",
        Category = {"acc", "acc_foldstock", "acc_sling", "acc_duffle", "perk_extendedmag"},
        AttachSound = "tacrp/weapons/flashlight_on.wav",
        DetachSound = "tacrp/weapons/flashlight_off.wav",
    },
    [5] = {
        PrintName = "Bolt",
        Category = {"bolt_automatic"},
        AttachSound = "TacRP/weapons/flashlight_on.wav",
        DetachSound = "TacRP/weapons/flashlight_off.wav",
    },
    [6] = {
        PrintName = "Trigger",
        Category = {"trigger_auto"},
        AttachSound = "TacRP/weapons/flashlight_on.wav",
        DetachSound = "TacRP/weapons/flashlight_off.wav",
    },
    [7] = {
        PrintName = "Ammo",
        Category = {"ammo_rifle"},
        AttachSound = "TacRP/weapons/flashlight_on.wav",
        DetachSound = "TacRP/weapons/flashlight_off.wav",
    },
    [8] = {
        PrintName = "Perk",
        Category = {"perk", "perk_melee", "perk_shooting", "perk_reload"},
        AttachSound = "tacrp/weapons/flashlight_on.wav",
        DetachSound = "tacrp/weapons/flashlight_off.wav",
    },
}
```