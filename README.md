# Project Phoenix — Business Assessment (one-page site)

A single-page lead-capture assessment. Answers are written to a Supabase table
(`assessment_responses`, insert-only) and can be fed into Claude to generate a
strategy/report for the business.

## Deploy
Static site — no build step. Deploy the folder to Vercel (framework preset: Other).

## Config (in index.html <script>)
- SUPABASE_URL / SUPABASE_ANON — the public project URL + anon key (safe to expose).
- BOOKING_URL — optional Cal.com/Calendly link shown on the thank-you screen.

## Data
Submissions land in Supabase → table `assessment_responses`. Only the service role
(dashboard) can read them; the public form can only insert.
