# Properties
This class has a series of properties which require specific units
### Armor.thickness
Thickness of armor in mm
### Armor.density
Density of armor in g/cm3
### Armor.effective_thickness
LEAVE THIS EMPTY


# Methods
This class, located in `Armor.cs`, contains two methods.

### CalculatePenetrationDepth()
This method requires two arguments. An `Armor` object and a `Projectile` object. This method uses [Newton's Penetration Approximation](https://en.wikipedia.org/wiki/Impact_depth). 

### CalculateEffectiveArmor()
This method requires two arguments. An `Armor` object and a `Projectile` object. This method uses the following formula: 



## $$x = \frac{w}{\cos (\theta)}$$



