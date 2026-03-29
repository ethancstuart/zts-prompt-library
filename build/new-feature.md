# Build: New Feature

## Context
Use this when you want to add a new feature to your project.

## Prompt

```
I want to add [feature description] to my [project type] project.

Tech stack: [e.g., Next.js 15, TypeScript, Supabase, Tailwind CSS]

Here's what it should do:
- [Behavior 1]
- [Behavior 2]
- [Behavior 3]

It should live at [route/location in the app].

Users interact with it by [describe the user flow].

Please create the necessary files. Follow these conventions:
- Server components by default, "use client" only when needed
- TypeScript strict mode
- Use existing UI components from @/components/ui/
- Mobile-first responsive design
```

## Example

```
I want to add a referral dashboard to my Next.js course platform.

Tech stack: Next.js 15, TypeScript, Supabase, Tailwind CSS, shadcn/ui

Here's what it should do:
- Show the user's unique referral code with a copy button
- Display a list of people they've referred (name, signup date)
- Show progress toward a "Referral Champion" badge (3 referrals needed)

It should live at /referrals (authenticated route).

Users interact with it by copying their referral link and sharing it. When someone signs up with their code, it appears in the list.
```

## Tips
- Be specific about the tech stack so the AI uses the right patterns
- Describe the user flow, not just the data model
- Reference existing patterns in your codebase ("follow the pattern in /dashboard")
