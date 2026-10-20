# Transition

A transition between states (transition usage).

`Transition` is one of the **friendly builder** classes — the
name without a `Builder`/`Usage`/`Definition` suffix. It is a
subclass of `Builder` and produces a `*Usage` node.

## Usage

```python
from sysml2py import Transition

IdleToActive = Transition('IdleToActive')
print(IdleToActive.dump())
```

```sysml
transition IdleToActive;
```

`Transition` has **no definition form** — `Transition('X',
kind='definition')` raises `ValueError`, because SysML v2
has no `transition definition` construct. (The generator
refuses rather than emit something it can't cast back.)

## Related

- Back to the [class catalog](Class-Catalog)
- [`TransitionUsageBuilder`](Constructors) — the explicit name
  for this builder
- [Friendly builder API tutorial](The-Builder-API)
