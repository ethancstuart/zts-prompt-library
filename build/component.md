# Build: React Component

## Context
Use this when you need a specific UI component.

## Prompt

```
Create a React component called [ComponentName] with these requirements:

Props:
- [propName]: [type] — [description]
- [propName]: [type] — [description]

Behavior:
- [What it does when rendered]
- [What happens on user interaction]
- [Loading/error/empty states]

Styling:
- Use Tailwind CSS classes
- [Specific layout: card, modal, form, etc.]
- [Responsive behavior]
- Dark mode compatible

Place it in: [file path]
```

## Example

```
Create a React component called FoundingCounter with these requirements:

Props: none (fetches its own data)

Behavior:
- On mount, fetches /api/founding-spots to get remaining spots
- Displays "X of 100 founding member spots remaining · Ends Apr 15"
- If fetch fails, renders nothing (silent failure)

Styling:
- Use Tailwind CSS classes
- Small text, amber/warning color
- Centered, used inline in hero sections

Place it in: src/components/marketing/founding-counter.tsx
```
