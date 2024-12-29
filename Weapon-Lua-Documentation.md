This documents all the fields in a TacRP weapon's Lua file, what their purpose is, and what values should be used.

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

# Ballistics

# Miscellaneous Shooting

# Handling

# Hold Types and Positions

# Ammo and Reload

# Sounds

# Effects

# Animations

# Attachments