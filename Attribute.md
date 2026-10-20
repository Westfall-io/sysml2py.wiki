# Attribute

A value or property of a part (attribute usage).

`Attribute` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Attribute

mass = Attribute('mass')
print(mass.dump())
```

```sysml
attribute mass;
```

## Definition

```python
from sysml2py import Attribute

d = Attribute('mass', kind='definition')
print(d.dump())
```

```sysml
attribute def mass;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`AttributeUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
