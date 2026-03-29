# Deploy: Vercel

## Context
Use this when you're ready to deploy your Next.js project to Vercel.

## Prompt

```
Help me deploy my Next.js project to Vercel.

Current state:
- [Have I deployed before, or is this the first time?]
- [Is the repo on GitHub?]
- [Do I have a Vercel account?]

Environment variables needed:
- [List all env vars from .env.local]

Custom domain: [domain name, or "not yet"]

Please walk me through:
1. Connecting the repo to Vercel
2. Setting environment variables
3. Configuring the build settings (if non-default)
4. Setting up the custom domain (if applicable)
5. Verifying the deployment works
```

## Tips
- Make sure `npm run build` passes locally before deploying
- Double-check that all environment variables are set in Vercel's dashboard
- Vercel auto-deploys on every push to `main` — be aware of this
