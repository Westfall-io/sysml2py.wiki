# State

A state in a state machine (state usage).

`State` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import State

Idle = State('Idle')
print(Idle.dump())
```

```sysml
state Idle;
```

## Definition

```python
from sysml2py import State

d = State('Idle', kind='definition')
print(d.dump())
```

```sysml
state def Idle;
```

## Related

- Back to the [class catalog](Class-Catalog)
- [`StateUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
