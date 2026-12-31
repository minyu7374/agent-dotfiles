---
name: architectural-coherence
description: Review a module's design when adding a new implementation or provider, avoiding duplicate logic, resolving conflicting responsibilities, or restructuring a module or architecture. Skip routine local edits that leave the design intact.
---

# Architectural coherence

How would you organize the affected code if the requirement had been known
from the start? Compare that design with the current one. Act on differences
that affect correctness, consistency, or maintenance of the requested change.
Account for existing callers, compatibility, and migration costs.

- Reuse the existing structure when it fits. If a new variant would duplicate
  logic or leave a special case for the original, check where the shared
  behavior belongs and which differences the contract requires.
- Introduce an abstraction only when a current requirement or contract needs
  it. Keep peer implementations consistent in construction, naming, and layout.
- Separate responsibilities when their coupling gets in the way of this work.
  Rename or move code only where its existing name or location misrepresents
  its role in the changed design.

Check the affected paths together. Verify existing behavior that must remain
and the differences the new requirement calls for. Leave unrelated cleanup out.
