# Interface

A point of interaction between parts (interface usage).

`Interface` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Interface

powerPort = Interface('powerPort')
print(powerPort.dump())
```

```sysml
interface powerPort;
```

## Definition

```python
from sysml2py import Interface

d = Interface('powerPort', kind='definition')
print(d.dump())
```

```sysml
interface def powerPort;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`InterfaceUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
