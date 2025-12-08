This documents all the fields in a TacRP weapon's Lua file, what their purpose is, and what values should be used. The overview uses the AK-47 (`tacrp_ak47.lua`) as an example file. When making a new gun, you should copy the Lua file from the most similar existing gun and change its values.

While no high-level programming knowledge should be required, for expediency’s sake, this document assumes some foreknowledge of how Lua is formatted and terms related to the Source Engine. If you don’t recognize a term or don’t understand Lua formatting, you can reference the Valve Developer Community website or the Garry’s Mod Wiki.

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
> - Include the manufacturer whenever possible, except for Soviet firearms with too many manufacturers to list.
> - If the weapon's name is only by model, include the word "Model". (e.g. SW Model 500 instead of SW 500).
> - Omit ampersands (&) on manufacturers like H&K or S&W (e.g. HK MP5A3 instead of H&K MP5A3).
> - Omit double quotes, except for nicknames on Exotic weapons (e.g. PP-9 Klin instead of PP-9 "Klin")

`AbbrevName` is a shortened name of the weapon. This is used in TTT and other places where a full name would not fit.

`Category` determines the spawnmenu category the weapon goes to. By convention, this should be `Tactical RP` for regular guns, `Tactical RP (Extra)` for melees, grenades, special weapons and launchers, and `Tactical RP (Bonus)` for exotic weapons / stuff that doesn't fit in the main category.

`SubCatTier` determines the weapon's "tier", visible to players when using "Tiered" balance mode. This value has no tangible effect but should correlate to the performance of the weapons. The value should be exactly one of the following, including the preceding number:
- 0Exotic
- 1Elite
- 2Operator
- 3Security
- 4Consumer
- 5Value

`SubCatType` determines the weapon's sub-category in the spawnmenu. The value should be exactly one of the following, including the preceding number:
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

> The preceding number is used for sorting in the spawnmenu.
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

`Description` is shown in the spawnmenu tooltip and customization menu. Keep it to 4 lines in the customization box, or 3 if you also include a quote.

`Description_Quote` is an optional quote on the bottom of the description box, shown in italics. The text will shrink a bit, giving this a longer length limit than the description, but it will still overlap if too long.

> By convention, quotes come from action movies and video games that prominently feature the gun, or some famous phrase associated with it.

`Trivia_Caliber`, `Trivia_Manufacturer`, and `Trivia_Year` are self-explanatory and purely for flavor.

`Faction` is flavor and should be set to one of the following values exactly (no double quotes):
- `TacRP.FACTION_COALITION`: Coalition, or CS Counter-Terrorists
- `TacRP.FACTION_MILITIA`: Militia, or CS Terrorists
- `TacRP.FACTION_NEUTRAL`: Non-aligned 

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

`Slot` determines which slot the weapon occupies in the inventory, starting from 0 (so `Slot = 0` puts it in the same slot as the Physics Gun).

> By convention, Melees = 0, Secondaries = 1 (goes on your thigh), and Primaries = 2 (goes on your back). This is intended to work with slot limits, so someone carrying an RPG-7 cannot also carry a primary weapon.

`SlotAlt` is the slot when HL2-styled slots are enabled.

> For SlotAlt conventions, SMGs/Assault Rifles = 2, Shotguns/Snipers = 3, Launchers = 4.

*below is work in progress*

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

Weapons' stats in the Lua file correlate to their Tiered stats. When a different balance mode is enabled (Untiered or TTT), stats from this table will override the ones in the Lua file. You should use the same fields in here.

> Tangent on balance considerations:
>
> TacRP's tier system is intended to help the weapon base function in different gameplay environments. Tiered is made for gamemodes with an economy system (e.g. DarkRP), TTT is for TTT, and Untiered is for most other modes.
>
> In Tiered balance, lower tier weapons tend to have slightly worse performance than higher tier weapons. This increases the overall time-to-kill, which is preferable in roleplay gamemodes.
>
> Only some Value tier weapons have innate jam chance, generally reserved to junk/antique guns. If a gun has a jam chance, it is typically reduced significantly (but not removed) in other balance modes. Also remember to add bolt_jammable to the bolt attachment categories.
>
> Untiered weapons have around the lethality of Operator grade weapons. Generally, Operator grade weapons are not modified in Untiered balance, lower tier weapons gets buffed, and higher tier weapons get nerfed.
>
> TTT balance reduces all weapons' damage significantly to match vanilla TTT weapons in terms of lethality. This usually means also reducing the firerate of the weapons.
>
> An additional quirk of Untiered/TTT balance is that Marksman Rifles and Sniper Rifles have reverse damage ramping (close range does less damage).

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

`Damage_Max` and `Damage_Min` are the maximum and minimum amount of base damage (before hitgroup modifiers and armor protection values are applied) that the weapon will do, respectively.

`Range_Min` is the maximum range, in Hammer Units, upto which the weapon will deal its maximum damage. After this distance, damage will begin to fall off.

`Range_Max` is the range at which the weapon's damage will have dropped off to its minimum damage.
> The difference between the minimum and maximum ranges determines the severity of damage dropoff.

`Penetration` is how far, in hU, into solid materials the weapon's bullets will penetrate. The penetration value is based off of the "metal" surface type.

`Armor_Penetration` determines how much of incoming damage will be blocked by a player's armor. 
> The Half-Life 2 armor system, by default, will block 33% of incoming damage, which will be the case if this value is 0. A value of 1 means the weapon ignores armor and all incoming damage will be taken from the player's health.

`BodyDamageMultipliers` affects how damage is modified depending on what body parts are hit.
> These are the default Half-Life2 hitgroups, and their names should be self-explanatory for the most part.
> The values defined for each hitgroup is how much incoming damage will be multiplied for that body part.
> For example, a value of 5 for the Head hitgroup means that headshots deal five times the base damage.

> The weapon's "maximum damage" is merely the damage it will do to an unarmored target, within its minimum range, before any hitgroup modifiers.
> To get a good idea of a weapon's killing power, reference the paper doll damage display in the customize menu and the time-to-kill stat in the stats display.

`MuzzleVelocity` is the speed, in hu/s, at which projectiles fly when physical bullets are enabled. This value will also determine the length of the physbullet's hitscan trace, with larger values travelling further.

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
`Firemodes` are the weapon's available firemodes. If there is only a single firemode then this should be written "Firemode" (singular). Valid firemode values are:
- 1 = Semi-automatic
- 2 = Fully-automatic
- -X = Burst-fire. -- This can be any negative value with the number corresponding to the number of shots to fire. For example: "-3" would be a three round burst, "-2" is two round burst, etc.

> Manual-action weapons, such as pump-action shotguns or bolt-action rifles, are actually considered semi-automatic weapons with low rates of fire.
> Try and line up the rate of fire to the animation of the weapon being pumped/bolted or use the 'ShootTimeMult' stat discussed further down.
>
> In these cases, you can also use the stat 'FiremodeName' to distinguish a manual-action weapon from a true semi-auto. This is purely cosmetic and only used externally for differentiation.

If a weapon features burst fire additional stats can be employed to fine tune its behavior.

`RunawayBurst` determines whether or not a burst can be interrupted. If true, the weapon will fire the full number of shots in a burst even if the trigger is released partway through one.

`PostBurstDelay` is the amount of time, in seconds, after a burst before another one can be fired. This will only affect the burst-fire mode.

`RPM` is the weapon's rate of fire, in rounds per minute. This value can be modified depending on firemode with `RPMMultBurst` and `RPMMultSemi` respectively.

> Before we describe anything below, we first have to establish what "bloom" is.
>
> "Bloom" is a mechanic in FPS games where the longer one shoots for the more penalties to their accuracy or recoil are applied.
> Bloom is accumulated over the course of a series of consecutive shots, automatic or not (which hereafter will be referred to as a "burst," not to be confused with burst-fire) and dissipates when not shooting.
>
> TacRP has two different bloom behavior modes that affect different shooting stats.
>
> In the first mode, which is the default behavior, bloom will affect a weapon's spread. Shooting for longer results in shots being less accurate, while the recoil kick will stay consistent over the entire burst.
>
> In the second mode bloom affects a weapon's recoil. Shooting for longer will make each successive shot move your point of aim more dramatically, while spread will stay consistent over the entire burst.
>
> These modes can be toggled via the spawnmenu or with the `tacrp_altrecoil` console command.
>
> This explanation is important as the stats here are confusingly named; many do not actually affect recoil, instead affecting bloom, but some in fact do.
> Keep this in mind when setting these values and always be aware of your bloom behavior setting to ensure you are getting the results you want.

`Spread` is the base spread value of the weapon, in radians. This is the spread angle when stationary, sighted and with no bloom.

`ShootTimeMult` scales the speed of the firing animation. Mostly used to line up an animation to the rate of fire or sound effects (as pumping/bolting sounds are sometimes part of the firing sound itself).

`RecoilResetInstant` if set to true will cause the bloom reset timer (see `RecoilResetTime`) to start running the moment the trigger is released. If false, the weapon's RPM will be taken into consideration and the reset timer will begin the next time the weapon is able to fire. Only really noticeable on weapons with a low rate of fire.

`RecoilPerShot` is how many units of bloom (see `RecoilSpreadPenalty`) are added with every shot.

`RecoilMaximum` is the maximum units of bloom that a weapon can accumulate. The weapon's bloom will stop increasing once this value is reached.

`RecoilResetTime` is the amount of time, in seconds, before which bloom will begin to dissipate. If `RecoilResetInstant` is true, this timer starts running the moment the trigger is released.

`RecoilDissipationRate` is the speed at which bloom dissipates. High values result in faster dissipation.

`RecoilFirstShotMult` will multiply the first shot in a burst by this this amount. The first shot in a burst is a shot fired with no bloom or the first shot fired after bloom starts dissipating.

`RecoilVisualKick` is the amount of screen movement experienced when firing the weapon. This is a purely visual effect and does not move your point of aim.

`RecoilKick` is the amount by which your point of aim is moved or "kicked" with each shot. In other words, _actual_ recoil.

`RecoilStability` determines the amount of horizontal recoil a weapon has. A value of 1 will make the weapon's recoil entirely vertical.

`RecoilSpreadPenalty` is the value of a single unit of bloom, in radians. This is the amount of bloom added per unit. If `RecoilPerShot` is 2, twice this value is added on every shot.

`HipfireSpreadPenalty` is the amount of spread penalty, in radians, applied when not sighted.

> If a weapon has undesirable bloom behavior when using alt recoil (bloom affecting weapon recoil), `RecoilAltMultiplier` can be used to modify `RecoilSpreadPenalty` when in that mode.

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

`MoveSpeedMult` is the speed penalty applied to the player's movement when the weapon is deployed. 

> For all movespeed stats, the player's base speed is multiplied by the inputted amount, so in this case `0.925` will result in the player moving at 92.5% their base movespeed with the weapon deployed.
>
> Unless otherwise noted, all movespeed penalties are additive and will stack on top of each other.

`ShootingSpeedMult` is the speed penalty applied when firing the weapon.

`SightedSpeedMult` is the speed penalty applied when aiming the weapon. 
> This penalty will not stack on top of the reload speed penalty (applicable if `Allow Aiming while Reloading` is enabled).

`ReloadSpeedMult` is the speed penalty applied when reloading the weapon.

`AimDownSightsTime` is the amount of time, in seconds, it takes to fully enter and exit the weapon's sights.

`SprintToFireTime` is the amount of time, in seconds, it takes to for the weapon to fully enter and exit the sprinting state.

`Sway` is the amount of sway applied to the weapon. Sway offsets the point of aim and is ignored when holding your breath in sights.

`ScopedSway` is the amount by which sway is multiplied when aiming.

`FreeAimMaxAngle` is the maximum angle of free aim offset a weapon can achieve.
> Free aim is a mechanic where a weapon's point of aim will move off-center when looking around in hipfire. The range of free aim can be anywhere within a 360-degree cone with a radius of the above defined angle.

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

`HoldType` is the pose, or holdtype, used by players in third person when holding this weapon. For a list of valid holdtypes, see the Garry's Mod Wiki.

`HoldTypeSprint` is the same as above, but will be used when sprinting. 
> Typically, this is set to `none` for handguns and `passive` for long guns.

`HoldTypeBlindFire` is used to alter the default holdtype in blindfire. Set to false to use the default holdtype.

`GestureShoot` is the animation, or gesture, used by players in third person when firing the weapon. For a list of valid gestures, see the Garry's Mod Wiki.

`Gesture Reload` is the same as above, but will be used when reloading.

> Stats suffixed with `Pos` and `Ang` define the on-screen position of the viewmodel during various actions, offset from its origin. 
> 
> `Pos` is the position offset and `Ang` is the angle offset.

`Passive` is used when the weapon is held at the ready in hipfire.

`BlindFire` is used when the weapon is held in blindfire, specifically the "up" position. 
> If you need to alter the left and right blindfire positions, use `BlindFireLeft` and `BlindFireRight` respectively.

`Sprint` is used when sprinting. This position will also be used whenever the weapon is lowered.

`Sight` is used when the weapon is aimed. 
> This position is used to align sights. For an easy way to do this, use the command `developer 1` in the console to enable the developer crosshair, which shows the true center of the screen at all times.

`Corrective` is used to tweak the `Sight` position when using holographic optics, such as the Red Dot or EoTech. Adjust this if the weapon's position is correct when using ironsights but disjointed when using optics.

`HolsterVisible` determines if the weapon will be visible on the player's body when holstered.

`HolsterSlot` is where on the player the weapon will be displayed when holstered. Use `TacRP.HOLSTER_SLOT_BACK` to place on your back (typically used for long guns) and `TacRP.HOLSTER_SLOT_PISTOL` to place on your leg (typically used for pistols and short guns).

`HolsterPos` and `HolsterAng` function the same as the previously described position and angle stats, but are used to modify the holster position.

# Ammo and Reload
```lua
SWEP.ClipSize = 30 // The weapon’s magazine size. (its called clipsize cuz thats a source thing, dont bring it up)
SWEP.Ammo = "smg1" // The weapon’s ammotype. Uses HL2 ammotypes (see Garry’s Mod Wiki or Valve Developer Community).
If you want the weapon to use an expanded ammotype when expanded ammos are enabled, use “SWEP.Ammo_Expanded.” Valid expanded ammotypes are:
ti_pistol_light
ti_pistol_heavy
ti_pdw
ti_rifle
ti_sniper

SWEP.ReloadTimeMult = 1 // Amount by which the speed of the reload animation is multiplied. Reload times are calculated using the length of the weapon’s reload animation.
SWEP.DropMagazineModel = "models/weapons/tacint/magazines/ak47.mdl" // If applicable, the model for the weapon’s dropped magazine. Weapons that use shotgun reloads will not drop magazines. Removing this line or setting the field to false will also disable magazine dropping.
SWEP.DropMagazineImpact = "metal" // What impact sounds should the dropped magazine use. Valid sounds are “metal”, “plastic”, and “pistol.”

SWEP.ReloadUpInTime = 1.65 // The amount of time to wait before the magazine’s ammo is restored. Should correspond to the magazine visually being inserted into the weapon. Does not affect the actual reload time.
SWEP.DropMagazineTime = 0.65 // The amount of time to wait before spawning the dropped magazine.
```

# Sounds
```lua
local path = "tacrp/weapons/ak47/ak47_" // Not mandatory but a useful Lua function where you can alias a phrase to a longer string. Useful in the case of defining sounds so you do not have to type the full path of the sound file every time you define a sound. You can have as many of these as you want or you can choose to not use them at all.

SWEP.Sound_Shoot = "^" .. path .. "fire-1.wav" // The weapon’s firing sound.
In this example we see proper usage of our path variable. The carrot (“^”) is used for a Source Engine function that relates to distant sounds, which is beyond the scope of this guide. The double periods (“..”) are used in Lua to connect phrases in a string. In this case, we are using the path variable we defined earlier to condense what would’ve been a long file path into something that’s way easier to type out many times.

SWEP.Sound_Shoot_Silenced = path .. "fire_silenced-1.wav" // The weapons firing sound, when a suppressor is fitted.

SWEP.Vol_Shoot = 120 // The volume of the weapon’s firing sound, in decibels.
SWEP.ShootPitchVariance = 2.5 // The amount by which the firing sound’s pitch can vary.

// These functions add soundscripts correlating to the sound event calls in the weapon's viewmodel QC file.
// You should have a corresponding sound event with the same name as the name here in order for it to work.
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

# Effects
```lua
// The QC attachment for the muzzle flash effect.
SWEP.QCA_Muzzle = 1
// The QC attachment for the shell ejection effect.
SWEP.QCA_Eject = 2

SWEP.MuzzleEffect = "muzzleflash_ak47" // The muzzle flash effect to use for the weapon. Valid muzzle flash effects are:
muzzleflash_smg
muzzleflash_smg_bizon
muzzleflash_shotgun
muzzleflash_slug
muzzleflash_slug_flame
muzzleflash_pistol
muzzleflash_pistol_cleric
muzzleflash_pistol_deagle
muzzleflash_suppressed
muzzleflash_mp5
muzzleflash_MINIMI
muzzleflash_m79
muzzleflash_m14
muzzleflash_ak47
muzzleflash_ak74
muzzleflash_m82_tacrp
muzzleflash_m82_rico
muzzleflash_m3
muzzleflash_1
muzzleflash_3
muzzleflash_4
muzzleflash_5
muzzleflash_6

SWEP.EjectEffect = 2 // The shell eject effect to use for the weapon. Valid eject effects range from 1 to 3.
1 = Pistol shell
2 = Rifle shell
3 = Shotgun shell
```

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
} // The animation translation table allows you to define what animations a weapon should use. You must be aware of what the animation sequences for the model are called.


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
} // Attachment elements are activated when an attachment in a certain slot is equipped. Used to do things such as fold folding stocks and adding rails when tacticals or optics are equipped. Elements to be activated are put either in the slot itself (see below) or in the attachment’s Lua, and will activate the element of the same name. The bodygroup settings for the viewmodel and worldmodel as defined here will be applied.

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