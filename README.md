# Startly

A planning tool for first-time founders aged 18 and older: an adaptive assessment, ranked business opportunities, a week-by-week launch plan, and a break-even calculator.

## How it works

- `index.html` is the whole site: a static page with no build step.
- Accounts and data use Supabase (project `startly-frankfurt`, eu-central-1). The key in the page is Supabase's public anon key, which is meant to be public.
- Every table uses row-level security, so each person can only read and change their own rows. Signed-out visitors get nothing.
- Sign-up requires a date of birth showing the person is 18 or older. The database checks this as well.

## Hosting

Deploy the repository to any static host (for example Vercel: Add New → Project → this repo → Deploy, with no settings needed).
Then, in Supabase → Authentication → URL Configuration, set **Site URL** to the deployed address so confirmation and password-reset emails link back to the site.
