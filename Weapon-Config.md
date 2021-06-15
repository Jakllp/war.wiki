## Basics
When war does not find a weapons.yml, it will create one from scratch with 3 example weapons.

You can then delete them, change them, create more weapons etc.

## How to add a Weapon
To add a weapon you have to do 2 things:
1. In the "names" section you write down the name you want the weapon to be
1. Then we copy-paste (simplest) one of the example weapons (so the entire block named after said weapon) and change the block-name (we don't want to create two P90s)

## Configuration values:
Let's go over the config-values:
| Value | Possible values | Description | Notes |
| ---- | ---- | ---- | ---- |
| Rate | Decimal | How many ticks need to pass between each shot | - |
| Power | Decimal | Changes the velocity and also bulletdrop | - |
| Spread | Decimal | Defines inaccuracy | lower = more accurate |
| sneakSpread | Decimal | Defines the spread when the player is sneaking | - |
| sprintSpread | Decimal | Defines the spread when the player is sprinting | - |
| additionalJumpSpread | Decimal | Defines the amount of spread which is added when the player is jumping | - |
| scopeSpread | Decimal | Factor for weapon accuracy when the player is scoped in | 10 -> 10 times more accurate |
| Damage | Decimal | Defines the damage dealt to the enemies | - |
| headshotDamage | Decimal | Defines the damage a headshot deals to the enemies | - |
| Knockback | Integer | Defines the knockback the target will experience | - |
| PierceLevel | 0-127 | Defines how many bodies the bullet can go through | 1 -> Will go through up to one enemy and might hit someone behind them |
| ProjectileCount | Integer | Defines how many bullets are fired per shot | - |
| Rapid | True/False | Wether or not the weapon is automatic - Only Bows/Crossbows can be NON-Automatic and work correctly | - |
| Scope | True/False | Wether or not the weapon has a scope | Left-Click |
| Sound | [SoundEffect](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) | Defines the sound a weapon will produce | - |
| Bullet | String | Defines the Material-Type a weapon will look for as ammo | only checks if said string is included in a Material -> "ARROW" also includes "TIPPED_ARROW"
