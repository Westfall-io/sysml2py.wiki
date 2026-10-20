# Constraint

A constraint on a model (constraint usage).

`Constraint` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Constraint

massConstraint = Constraint('massConstraint')
print(massConstraint.dump())
```

```sysml
constraint massConstraint;
```

## Definition

```python
from sysml2py import Constraint

d = Constraint('massConstraint', kind='definition')
print(d.dump())
```

```sysml
constraint def massConstraint;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`ConstraintUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
