# Debug: Error Trace

## Context
Use this when you have an error message and need help finding the root cause.

## Prompt

```
I'm getting this error:

[paste the full error message and stack trace]

It happens when: [describe what you were doing when the error occurred]

Expected behavior: [what should have happened instead]

Relevant code:
[paste the file/function where the error originates, or tell the AI to read it]

Tech stack: [e.g., Next.js 15, TypeScript, Supabase]

What I've already tried:
- [attempt 1]
- [attempt 2]
```

## Tips
- Always include the full error message, not just the first line
- Include the stack trace — it shows the exact file and line number
- Describe what triggered the error (specific action, URL, input)
- Mention what you've already tried so the AI doesn't repeat suggestions
