# Units

Value-bearing attributes are first-class in sysml2py. Pass a value and a
unit and the library renders the SysML `[unit]` syntax, importing the unit
automatically.

## Basic values

```python
from sysml2py import Attribute

Attribute('mass', value=1000, unit='kg').dump()
'attribute mass = 1000[kg];'
```

When the attribute lives in a container, the unit is imported as a
`public import` (SysML v2 / KERML-74 requires an explicit visibility
modifier — bare `import` is not valid):

```python
pkg = PackageBuilder('Rocket')
stage = Part('Stage_1')
stage.add(Attribute('mass', value=1000, unit='kg'))
pkg.add(stage)
print(pkg.dump())
```

```sysml
package Rocket
{
   public import SI::kg;
   part Stage_1
   {
      attribute mass = 1000[kg];
   }
}
```

## Using astropy quantities

If you prefer, pass an astropy `Quantity` and the unit is derived from it:

```python
import astropy.units as u
Attribute('mass', value=1000 * u.kg)
```

The sysml2py **runtime itself is pure standard library** — astropy is not
bundled. If you use this form, add `import astropy.units as u` and an
`astropy` dependency to your own project.

## Composite units

Systems like `m/s**2` and `/` denominators are supported by the generator's
unit handling (see the sysml2py-lab corpus tests and the units spec).
