# ObjectiveRequirement

An objective the system must meet (objective requirement usage).

`ObjectiveRequirement` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import ObjectiveRequirement

ob1 = ObjectiveRequirement('ob1')
print(ob1.dump())
```

```sysml
objective ob1;
```

`ObjectiveRequirement` has **no definition form** — `ObjectiveRequirement('X',
kind='definition')` raises `ValueError`, because SysML v2
has no `objective definition` construct. (The generator
refuses rather than emit something it can't cast back.)

## Related

- Back to the [class catalog](Class-Catalog)
- [`ObjectiveRequirementUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
