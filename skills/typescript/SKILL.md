---
name: typescript
description: Apply when writing, modifying, reviewing or refactoring TypeScript code and type definitions.
---

# TypeScript

- Prefer arrow functions over the `function` keyword.
- Use simple, appropriate types.
- Separate types from logic where practical; keep them in the component folder.
- Name component type files `<component>.d.ts`, not `<component>.types.d.ts`; do not create empty type files.
- Prefer ES module imports/exports over namespaces to keep code testable.
- Avoid unnecessary async code to improve readability and testability.
- Avoid redundant wrappers and property-by-property copies when the original object can be reused without changing semantics.
- Simplify mappings between different types where practical.
- Prefer functions of at most 20 LOC, balancing KISS against excessive fragmentation.

## Example

Prefer `const identity = (person: Person): Person => person;` over reconstructing the same object, provided a new object is not required.
