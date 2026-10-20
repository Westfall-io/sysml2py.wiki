# Requirement

A requirement the system must satisfy (requirement usage).

`Requirement` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Requirement

req1 = Requirement('req1')
print(req1.dump())
```

```sysml
requirement req1;
```

## Definition

```python
from sysml2py import Requirement

d = Requirement('req1', kind='definition')
print(d.dump())
```

```sysml
requirement def req1;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`RequirementUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
