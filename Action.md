# Action

A behavior that performs something (action usage).

`Action` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Action

DeploySolarArray = Action('DeploySolarArray')
print(DeploySolarArray.dump())
```

```sysml
action DeploySolarArray;
```

## Definition

```python
from sysml2py import Action

d = Action('DeploySolarArray', kind='definition')
print(d.dump())
```

```sysml
action def DeploySolarArray;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`ActionUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
