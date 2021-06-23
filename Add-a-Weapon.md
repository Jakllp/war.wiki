To add a weapon you have to do 3 things:
1. In the "names" section you need to insert the name of your weapon
1. Then you copy-paste one of the example weapons (the entire block named after said weapon) and change the name (we don't want to create two P90s)
1. Customize the values (see [Weapon-Config](https://github.com/Jakllp/war/wiki/Weapon-Config))

It should look something like this:
```
names:
- MyFirstWeapon
MyFirstWeapon:
    rate: 1
    power: 10
    spread: 2
    sneakSpread: 1.5
    sprintSpread: 4
    scopeSpread: 1
    additionalJumpSpread: 2.5
    damage: 3
    knockback: 20
    PierceLevel: 0
    ProjectileCount: 1
    rapid: true
    scope: false
    sound: ENTITY_BLAZE_SHOOT
    bullet: IRON_NUGGET
    headshotDamage: 5
```
