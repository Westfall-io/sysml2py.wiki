# UseCase

A use case the system supports (use case usage).

`UseCase` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import UseCase

Deploy = UseCase('Deploy')
print(Deploy.dump())
```

```sysml
use case Deploy;
```

## Definition

```python
from sysml2py import UseCase

d = UseCase('Deploy', kind='definition')
print(d.dump())
```

```sysml
use case def Deploy;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`UseCaseUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
