# Properties
Properties of the projectile have to be in specific units:
### Projectile.length
Used for penetration calculation in `Armor.CalculatePenetrationDepth()`. Length has to be in mm.
### Projectile.velocity
In disuse right now. Has to be in m/s
### Projectile.density
Has to be entered in g/cm3. Used for penetration calculation in `Armor.CalculatePenetrationDepth()`
### Projectile.angle
Used in `Armor.CalculateEffectiveThickness()`. Angle in degrees, will be converted to radians in the method.