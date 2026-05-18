# Yuvraj Sureka Research HQ

Premium institutional-style personal branding and finance research website built with Next.js App Router, TypeScript, Tailwind CSS, Framer Motion, shadcn-style UI primitives, and Supabase CMS/auth.

## Stack

- Next.js `16.2.6` App Router
- React `19.2.6`
- Tailwind CSS `4.3.0`
- Framer Motion `12.39.0`
- Supabase Auth, Postgres, Storage, and server-side admin actions
- Vercel-ready deployment

## Folder Structure

- `src/app` - App Router pages, auth routes, admin routes, and page metadata.
- `src/components` - Reusable layout, UI, CMS, dashboard, and animated sections.
- `src/lib` - Supabase clients, auth guards, content loaders, server actions, utilities, and shared types.
- `src/content/owner.ts` - Editable personal positioning, credentials, links, services, and navigation.
- `supabase/schema.sql` - Database tables, RLS policies, triggers, and storage buckets.

## Local Setup

1. Install Node `20.9+` or Node `22+`.
2. Install dependencies:

```bash
npm install
```

3. Copy environment variables:

```bash
cp .env.example .env.local
```

4. Create a Supabase project and run `supabase/schema.sql` in the Supabase SQL editor.
5. Fill `.env.local`:

```bash
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
ADMIN_EMAILS=your-admin-email@example.com
NEXT_PUBLIC_LINKEDIN_URL=...
NEXT_PUBLIC_X_URL=...
NEXT_PUBLIC_CALENDLY_URL=...
NEXT_PUBLIC_CONTACT_EMAIL=...
```

6. Run the site:

```bash
npm run dev
```

## Admin System

Admin access uses Supabase passwordless magic links plus `ADMIN_EMAILS`.

- Visitors can read published research and daily briefs.
- Visitors can download published PDF reports.
- Visitors cannot create, edit, delete, upload, approve requests, or publish content.
- Admin routes under `/admin` require a valid Supabase session and an allowlisted email.
- Server actions verify admin access before using the Supabase service-role key.

## Uploading And Editing Research

1. Sign in at `/login` using the email listed in `ADMIN_EMAILS`.
2. Open `/admin/research`.
3. Create or edit a research item.
4. Add title, category, tags, markdown content, SEO fields, references, and optional TradingView symbol.
5. Upload thumbnail images, chart images, and PDF research reports.
6. Save as `Draft` or `Published`.
7. Mark `Featured` to surface the item on the homepage.

## Daily Market Brief

Open `/admin/daily-brief` to edit the latest brief. It supports:

- Equities
- Bonds
- Commodities
- Crypto
- FX
- Macro events
- Key charts
- Key takeaway
- Full markdown brief
- Draft or published status

## Services Workflow

The public `/services` page creates service requests for Strategic Finance Consultation at `₹1500 per 30 minutes`.

Admin flow:

1. Review requests in `/admin/services`.
2. Approve or reject manually.
3. Add Razorpay or Stripe payment link after approval.
4. Add Calendly scheduling link after payment.
5. Update request status.

## Future Dashboard Integration

Dashboard modules live in `src/components/dashboard`.

- Replace `DashboardModule` slots with live widgets or API-backed components.
- Add new modules under `src/components/dashboard`.
- Keep each data source isolated in a small component or server loader.
- Use environment variables for API keys.
- Link dashboards you already built by editing `externalDashboards` in `src/content/owner.ts`.
- If a later dashboard supports embedding, replace the link card with an iframe or native React component inside `src/app/dashboard/page.tsx`.
- Add authenticated dashboards later by placing premium routes under protected route groups and reusing `requireAdmin` or a future tier-based auth guard.

## Vercel Deployment

1. Push the repository to GitHub.
2. Import the project in Vercel.
3. Set the Node runtime to `22.x` or at least `20.9+`.
4. Add all `.env.local` values as Vercel Environment Variables.
5. Deploy.
6. In Supabase Auth settings, add your production callback URL:

```text
https://your-domain.com/auth/callback
```

7. Set `NEXT_PUBLIC_SITE_URL=https://your-domain.com`.

## Production Notes

- Keep `SUPABASE_SERVICE_ROLE_KEY` server-only and never expose it to the browser.
- Use Supabase Storage bucket policies from `supabase/schema.sql`.
- Add Razorpay or Stripe webhooks before automated payment status updates.
- Add email notification provider credentials when you want request/approval emails automated.
