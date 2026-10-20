# Occurrence

Something that happens or exists over time (occurrence usage).

`Occurrence` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Occurrence

eclipse = Occurrence('eclipse')
print(eclipse.dump())
```

```sysml
occurrence eclipse;
```

## Definition

```python
from sysml2py import Occurrence

d = Occurrence('eclipse', kind='definition')
print(d.dump())
```

```sysml
occurrence def eclipse;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`OccurrenceUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
