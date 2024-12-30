This documents all the fields in a TacRP weapon's Lua file, what their purpose is, and what values should be used. The contents are specifically based on `tacrp_ak47.lua`. When making a new gun, you should copy the Lua file from the most similar existing gun and change its values.

While no high-level programming knowledge should be required, for expediency’s sake, this document assumes some foreknowledge of how Lua is formatted and terms related to the Source Engine. If you don’t recognize a term or don’t understand why Lua elements are written the way they are, you can reference the Valve Developer Community website or the Garry’s Mod Wiki.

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
The difference between the minimum and maximum ranges determines the severity of damage dropoff.

`Penetration` is how far into solid materials the weapon's bullets will penetrate. The penetration value is based off of the "metal" surface type and the value is in Hammer Units.

`Armor_Penetration` determines how much of incoming damage will be blocked by a player's armor. The Half-Life 2 armor system will block 33% of incoming damage, which will be the case if this value is 0. A value of 1 means the weapon ignores armor and all damage will be taken from the player's health.

`BodyDamageMultipliers` affects how damage is modified depending on what body parts are hit.
> These are the default Half-Life2 hitgroups, and their names should be self-explanatory for the most part.
> The values defined for each hitgroup is how much incoming damage will be multiplied for that body part.
> For example, a value of 5 for the Head hitgroup means that headshots deal five times the base damage.

> Overall damage is ultimately determined from a raw damage value, based on the range, with modifiers for armor pen and hitgroups applied additively on top of that value.
> The weapon's "maximum damage" is merely the damage it will do to an unarmored target, within its minimum range, without any hitgroup modifiers.

# Miscellaneous Shooting
```lua
SWEP.Firemodes = {
    2,
    1
} // The weapon’s firemodes. If a weapon only has a single firemode this should be written as “SWEP.Firemode” (singular).
Valid firemodes are:
1 // Semi-automatic
2 // Full-auto
-X // Burst-fire. Can be any negative number other than -1 to fire a burst of that amount. (i.e. “-2” would be a 2-round burst, “-3” would be a 3-round burst, etc.)

Weapons like pump-action shotguns and bolt-action rifles are, internally, just semi-auto weapons with slow rates of fire. “SWEP.FiremodeName” can be used to distinguish these weapons’ firemodes from true semi-autos, though the name is entirely cosmetic.

If a weapon is burst-fire, you can use “SWEP.RunawayBurst” and “SWEP.PostBurstDelay” to fine-tune the behavior. 
“RunawayBurst,” if true, means the weapon will fire its full burst uninterrupted without the need to hold the trigger down. If false, the burst can be interrupted by releasing the trigger during the burst.
“PostBurstDelay” defines the amount of time, in seconds, after a burst before the weapon can be fired again. Will only apply to the burst-fire mode and doesn’t affect things like semi-auto.

SWEP.RPM = 600 // The weapon’s rate of fire, in rounds per minute.

// To preface this section, we need to explain what exactly “bloom” is.

In TacRP, and a grand majority of other GMod weapon bases and FPS games, weapons accumulate “bloom” over the course of a burst. In this case, we use “burst” to refer to the time spent holding down the trigger on an automatic weapon or the series of shots a player takes before resting, and should not be confused for the burst-fire fire mode.

“Bloom” refers to the accumulation of spread/accuracy/recoil penalties over the course of a burst, with higher amounts of bloom granting harsher penalties per shot. More bloom equals worse accuracy or recoil. Shoot for longer, bloom goes up more. Stop shooting, bloom goes down and your accuracy/recoil returns to normal.

By default, bloom in TacRP affects a weapon’s spread, but if you’re using the alternate recoil mode, bloom will affect a weapon’s recoil instead.

The recoil stats below are rather confusingly named as they actually affect bloom, which can affect either spread OR recoil depending on what settings you are using.

Keep in mind that these stats affect shooting penalty accumulation and, unless otherwise noted, do not affect the actual recoil in all cases.

SWEP.Spread = 0.003 // The base spread applied to the weapon, in degrees. This is the amount of spread a shot will have with no bloom, the player standing still and the weapon sighted.

SWEP.ShootTimeMult = 0.5 // Affects the speed of the firing animation. Mainly used on pump-action/bolt-action weapons to ensure the firing animation visually matches the rate of fire.

SWEP.RecoilResetInstant = false // If true, bloom will begin to reset instantly after releasing the trigger.
SWEP.RecoilPerShot = 1 // How many units of bloom are added per shot.
SWEP.RecoilMaximum = 11 // The maximum amount of bloom that can be accumulated.
SWEP.RecoilResetTime = 0 // The amount of time, in seconds, after releasing the trigger before bloom begins to dissipate. 
SWEP.RecoilDissipationRate = 44 // The rate at which bloom dissipates. Higher values will mean faster dissipation.
SWEP.RecoilFirstShotMult = 1 // How much to multiply bloom by on the first shot of a burst.

SWEP.RecoilVisualKick = 0.75 // How much does the screen shake on each shot.

SWEP.RecoilKick = 4 // How much should we move the player’s point of aim upwards per shot. Unlike other “recoil” stats, this one actually affects recoil.
SWEP.RecoilStability = 0.35 // How much horizontal drift recoil kick will have. A value of 1 will make recoil perfectly vertical while a value of 0 will make recoil move any direction in a 180-degree cone.

SWEP.RecoilSpreadPenalty = 0.0018 // The amount of extra bloom that is applied with each successive shot of a burst. This amount constitutes a single “unit” of bloom.
SWEP.HipFireSpreadPenalty = 0.025 // The amount of additional spread (actual spread, not bloom) applied to the weapon when hip firing.
```

# Handling
```lua
SWEP.MoveSpeedMult = 0.925 // The percent of your base movespeed you move at with the weapon deployed. “0.925” would equate to moving at 92.5% your base movespeed.
SWEP.ShootingSpeedMult = 0.85 // The amount of additional movespeed penalty applied when shooting.
SWEP.SightedSpeedMult = 0.65 // The amount of additional movespeed penalty applied when sighted.

SWEP.ReloadSpeedMult = 0.5 // The amount of additional movespeed penalty applied when reloading the weapon.

SWEP.AimDownSightsTime = 0.35 // The amount of time, in seconds, it takes to fully enter and exit sights.
SWEP.SprintToFireTime = 0.38 // The amount of time it takes for the weapon to be able to fire after exiting sprint.

SWEP.Sway = 1 // The amount of base sway applied to the weapon.
SWEP.ScopedSway = 0.175 // The amount by which sway is multiplied when sighted.

SWEP.FreeAimMaxAngle = 4.5 // The maximum angle, in degrees, of a weapon’s free aim, defined as a 360-degree cone.
```

# Hold Types and Positions
```lua
SWEP.HoldType = "ar2" // The third person holdtype to use for this weapon. See the Garry’s Mod Wiki for a list of holdtypes.
SWEP.HoldTypeSprint = "passive" // The third person holdtype to use for this weapon when sprinting.
SWEP.HoldTypeBlindFire = false // Should this weapon use the unique thirdperson holdtype for blind fire.

SWEP.GestureShoot = ACT_HL2MP_GESTURE_RANGE_ATTACK_AR2 // Third person shoot gesture. See the Garry’s Mod Wiki for a list of player gestures.
SWEP.GestureReload = ACT_HL2MP_GESTURE_RELOAD_SMG1 // Third person reload gesture.

SWEP.PassiveAng = Angle(0, 0, 0)
SWEP.PassivePos = Vector(0, -2, -4)
// The position of the weapon on screen when passive.

SWEP.BlindFireAng = Angle(0, 5, 0)
SWEP.BlindFirePos = Vector(3, -2, -5)
// The position of the weapon on screen when blind firing. This only affects upwards blind fire. To change the position of left and right blindfire use “BlindFireLeftPos/BlindFireLeftAng” and “BlindFireRightPos/BlindFireRightAng” instead.

SWEP.SprintAng = Angle(30, -15, 0)
SWEP.SprintPos = Vector(5, 0, -2)
// The position of the weapon on screen when sprinting.

SWEP.SightAng = Angle(0.05, 0, 0)
SWEP.SightPos = Vector(-4.66, -7.5, -2.9)
// The position of the weapon on screen when sighted. To line up a weapon’s iron sights, type “developer 1” in the console to enable the dev crosshair that shows the center of the screen.

SWEP.CorrectivePos = Vector(0, 0, -0.05)
SWEP.CorrectiveAng = Angle(0.75, 0.7, 0)
// A sight position modifier to fix inconsistencies with holosights. Use this if the weapon’s viewmodel is misaligned when a holosight is equipped.

SWEP.HolsterVisible = true // Should the weapon be visible on the player when holstered.
SWEP.HolsterSlot = TacRP.HOLSTER_SLOT_BACK // The holster slot the weapon should be placed in. Use TacRP.HOLSTER_SLOT_BACK for long guns and TacRP.HOLSTER_SLOT_PISTOL for handguns or short weapons.
SWEP.HolsterPos = Vector(5, -2, -6)
SWEP.HolsterAng = Angle(0, 0, 0)
// Position and angle adjustments for the weapon’s holstered model.
```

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