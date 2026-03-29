# Refactor: Simplify

## Context
Use this when code works but is overly complex, hard to read, or has unnecessary abstractions.

## Prompt

```
Simplify this code while preserving its exact behavior:

[paste the code]

Specific concerns:
- [e.g., too many nested conditionals]
- [e.g., abstraction that's only used once]
- [e.g., could use a built-in API instead of manual logic]

Constraints:
- Don't change the function signature or return type
- Don't change any external behavior
- Keep TypeScript strict mode compatible
```

## Tips
- "Simplify" means fewer lines, fewer abstractions, easier to read
- If you're not sure it's too complex, it probably isn't — don't refactor for the sake of it
- Ask the AI to explain what each part does before simplifying, to make sure nothing is lost
