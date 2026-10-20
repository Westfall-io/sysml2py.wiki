# Connection

A link between two things (connection usage).

`Connection` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Connection

mainLink = Connection('mainLink')
print(mainLink.dump())
```

```sysml
connection mainLink;
```

## Definition

```python
from sysml2py import Connection

d = Connection('mainLink', kind='definition')
print(d.dump())
```

```sysml
connection def mainLink;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`ConnectionUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
