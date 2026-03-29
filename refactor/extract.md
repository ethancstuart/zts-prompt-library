# Refactor: Extract Reusable Logic

## Context
Use this when you notice duplicated logic that should be a shared utility, hook, or component.

## Prompt

```
I have duplicated logic in these files:

File 1: [path]
[paste the relevant code section]

File 2: [path]
[paste the relevant code section]

Please extract the shared logic into:
- Location: [e.g., src/lib/utils.ts, src/hooks/useX.ts, src/components/shared/]
- Name: [suggested function/hook/component name]

Then update both files to use the extracted version.

Requirements:
- TypeScript with proper types
- Handle edge cases from both usages
- Export with a clear, descriptive name
```
