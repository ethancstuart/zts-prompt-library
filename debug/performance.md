# Debug: Performance Issue

## Context
Use this when your app is slow and you need to diagnose why.

## Prompt

```
My [page/API route/component] at [path] is slow. Here's what I'm seeing:

Symptom: [e.g., page takes 3+ seconds to load, API responds in 2s]
When: [always / under load / specific conditions]

Current implementation:
[describe or paste the relevant code]

Data involved:
- [How many rows/records]
- [Database queries being made]
- [External API calls]

I suspect it might be: [your hypothesis, if any]

Please help me:
1. Identify the bottleneck
2. Suggest fixes, prioritized by impact
3. Show me the code changes
```
