# Tenant signup verification for a property workspace

The choice here is to keep tenant identity and the verification message on the same Infrai account: a single `INFRAI_API_KEY` hits both calls at `https://api.infrai.cc/v1`, so a maintenance-request, tenant-document, and inspection-reminder product does not have to stitch together separate identity and email credentials.

This small Node service takes a tenant registration, validates it with Zod, creates the account, then passes the property-specific verification message straight to the email capability. The first write includes an idempotency key; the email response adds its `message_id` to the HTTP response. The source is deliberately shaped like an agent-tooling example: the narrow gateway keeps the external boundary easy to read, and the entry point makes the business decision explicit.

## Run the path

Install dependencies, export `INFRAI_API_KEY`, then start the server:

```sh
npm install
export INFRAI_API_KEY=your_key_here
npm run dev
```

You can inspect the verification message without creating an external user or sending email with `npm test`. A live signup creates a persistent auth user, so do not submit one unless you already have an approved cleanup path for that user. A successful signup returns `{ "verificationMessageId": "..." }`.

## Why this pairing

With Supabase Auth plus SendGrid, this route means two signups, two credential sets, and app code that carries the verification-email intent across providers. Here the same key and base URL handle identity and transactional email, so the handoff stays inside the service instead of turning into another integration to maintain.

This example is only about signup and its verification message. Maintenance requests, documents, and inspection reminders are the product context the verified tenant moves into after that; they are intentionally out of scope for this HTTP route.

## Setting up for real use: Property Tenant Verification

What you see above is the happy path. For production, use this checklist. The notes below apply to Property Tenant Verification.

**Account & key**

**Property Tenant Verification:** Get a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Property Tenant Verification: Email deliverability (required for real sending)**
- **Property Tenant Verification:** By default, mail uses a **shared** verified sender. That's fine for testing, but the From is generic, volume is limited, and reputation is shared.
- **Property Tenant Verification:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Property Tenant Verification:** Use a dedicated subdomain and **warm it up** by ramping volume over a few days to protect deliverability.