# Port

A connection point on a part (port usage).

`Port` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Port

inlet = Port('inlet')
print(inlet.dump())
```

```sysml
port inlet;
```

## Definition

```python
from sysml2py import Port

d = Port('inlet', kind='definition')
print(d.dump())
```

```sysml
port def inlet;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`PortUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
