# Part

A component or subsystem of the system (part usage).

`Part` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Part

Stage_1 = Part('Stage_1')
print(Stage_1.dump())
```

```sysml
part Stage_1;
```

## Definition

```python
from sysml2py import Part

d = Part('Stage_1', kind='definition')
print(d.dump())
```

```sysml
part def Stage_1;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`PartUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
