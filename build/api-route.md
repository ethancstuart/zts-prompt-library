# Build: API Route

## Context
Use this when you need a new API endpoint.

## Prompt

```
Create a Next.js API route at [path] that:

Method: [GET / POST / PUT / DELETE]
Auth: [public / Bearer token / session required]

Input: [describe request body or query params]

Logic:
1. [Step 1]
2. [Step 2]
3. [Step 3]

Response: [describe the JSON response shape]

Error handling:
- [What should return 400]
- [What should return 401/403]
- [What should return 500]

Additional requirements:
- [Rate limiting?]
- [Caching/ISR?]
- [Idempotency?]
```

## Example

```
Create a Next.js API route at /api/founding-spots that:

Method: GET
Auth: public (no auth required)

Input: none

Logic:
1. Retrieve the Stripe coupon using process.env.STRIPE_COUPON_FOUNDING
2. Calculate remaining spots: max_redemptions - times_redeemed
3. Return the count

Response: { remaining: number, total: number, deadline: string }

Error handling:
- 500 if coupon ID is not configured
- 500 if Stripe API call fails

Additional requirements:
- ISR cached for 5 minutes (export const revalidate = 300)
```
