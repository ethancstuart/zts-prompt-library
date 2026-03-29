# Deploy: Database Migration

## Context
Use this when you need to modify your database schema (add tables, columns, indexes, etc.).

## Prompt

```
I need to create a database migration for [Supabase / PostgreSQL].

What I want to change:
- [e.g., Add a `github_username` column to the `profiles` table]
- [e.g., Create a new `referral_rewards` table]

Requirements:
- [Column types and constraints]
- [Default values]
- [Nullable or required]
- [Foreign keys]
- [RLS policies needed]

Please create:
1. The migration SQL file
2. Any TypeScript type updates needed
3. Any code changes to use the new schema

Migration file should go in: [e.g., supabase/migrations/]
Name format: [e.g., 006_description.sql]
```

## Tips
- Always use `IF NOT EXISTS` / `IF NOT EXISTS` for safety
- Test migrations on a branch/staging database first
- Include both the "up" migration and a comment showing how to reverse it
- Update your TypeScript types to match the new schema
