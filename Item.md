# Item

A physical or conceptual thing that flows (item usage).

`Item` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Item

propellant = Item('propellant')
print(propellant.dump())
```

```sysml
item propellant;
```

## Definition

```python
from sysml2py import Item

d = Item('propellant', kind='definition')
print(d.dump())
```

```sysml
item def propellant;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`ItemUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
