# TripSplit: account system setup

## 1. Database
Run the migrations in order against your Supabase project (`supabase db push`, or paste them into the SQL editor):
1. `supabase/migrations/0001_init.sql`
2. `supabase/migrations/0002_auth_profiles.sql` (profiles, signup trigger, least-privilege grants, avatar bucket and policies)
3. `supabase/migrations/0003_trips_groups.sql` (trips, roles, invitations, permission-checked functions, cover-image bucket)
4. `supabase/migrations/0004_expenses.sql` (split engine, multi-currency expenses, categories, receipt bucket)
5. `supabase/migrations/0005_settlements.sql` (balances, refunds, payment records and confirmation)

## 2. Supabase dashboard (Authentication)
- **URL configuration:** Site URL = your `NEXT_PUBLIC_SITE_URL`. Add `<site>/auth/confirm` and `<site>/auth/callback` to the Redirect URLs.
- **Providers > Email:** turn on **Confirm email**. Set the minimum password length to **10**.
- **Email templates** (the app exchanges a one-time token at `/auth/confirm`):
  - Confirm signup: link to `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=signup`
  - Reset password: link to `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=recovery&next=/reset-password`
- **SMTP:** Supabase's built-in email sender is heavily rate-limited. Configure custom SMTP before real users arrive.
- **Google (optional):** create an OAuth client in Google Cloud, add Supabase's callback URL (`https://<ref>.supabase.co/auth/v1/callback`), enter the client ID and secret under Providers > Google, then set `NEXT_PUBLIC_ENABLE_GOOGLE=true`.

## 2b. Invitations: how email invitations work
TripSplit has no email-sending service yet (that needs a provider such as Resend or your SMTP). An email invitation is recorded against the invited address; when that person signs in with that **verified** email, it appears on their *My trips* page to accept or decline. After creating one, the owner or admin also gets a link and an **Open in your email app** button to send it themselves. Link and code invitations need the trip's *Anyone with the link or code* setting.

## 3. Environment
Copy `.env.example` to `.env.local` and fill in the project URL and anon key. Never use the `service_role` key in this app.

## 4. Run and test
```
npm install
npm run dev
npm test        # unit tests + database security tests (embedded Postgres)
npm run typecheck && npm run lint
```
End-to-end flow test (uses a fake auth server, not real Supabase):
```
npm run build
node tests/integration/mock-supabase.mjs        # terminal 1
npm start -- -p 3100                            # terminal 2
npm run test:e2e                                # terminal 3 (auth flow + trip pages)
```
Build and start with `NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54399`, any 20+ character anon key, and `NEXT_PUBLIC_SITE_URL=http://127.0.0.1:3100`.

## Not yet verified against real Supabase
Run through these once after setup (the database logic itself is tested in a real Postgres engine, but not Supabase's hosted services): sign up and receive the real email, click the verification link, log in, reset a password from a real email, Google sign-in (if enabled), and upload an avatar.

Settling up: record a payment as the payer and confirm it as the receiver (a second account), reject one, cancel one, void a confirmed one as an owner, and record a refund. How it works: `docs/BALANCES-AND-SETTLEMENT.md`.

Expenses: add one of each split method (equal, unequal, percent, shares), one in a foreign currency, one with a receipt photo, edit and delete your own, and confirm another member cannot edit yours. How the maths works: `docs/EXPENSE-MATH.md`.

Trips: create a trip with a cover image, invite a second account by email and by link/code, accept as that account, add an expense as each role, and delete a trip that has expenses.
