---
name: component-design
description: Apply when creating, modifying or restructuring components, including logic, templates, styles and subcomponents.
---

# Component design

- Follow KISS; prefer small, standalone components and reusable shared logic (e.g. logging, localStorage and API access).
- Prefer files of at most 100 LOC and functions of at most 20 LOC; avoid excessive fragmentation.
- Use one folder per component; match the main filename and related file basenames to the folder name.
- Separate types and styles from logic where practical, keeping them in the component folder.
- For larger components (>50 LOC), avoid mixing HTML/CSS and logic; import or reference separate files where practical.
- Group related subcomponents in dedicated subfolders.
- Create only necessary files.

## Example

```text
src/components/target-input/
├── target-input.ts
├── target-input.spec.ts
├── target-input.d.ts
├── target-input.md
├── target-input.css
├── parser/
│   └── parser.ts
└── validator/
    └── validator.ts
```
