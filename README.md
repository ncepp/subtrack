# SUBTRACK

A bilingual (French / English) subscription-tracking SaaS landing page.

## Current status

This repository currently contains the public-facing landing page and a responsive, illustrative dashboard preview. The dashboard data is fictional and the app does not yet include authentication, persistent subscription records, reminders, or payments.

## Files

- `index.html` — landing page and demo preview
- `styles.css` — responsive premium dark UI
- `app.js` — French/English translations and language preference

## Run locally

Open `index.html` in a browser, or enable GitHub Pages from the repository settings (Deploy from a branch: `main`, folder: `/ (root)`).

## Planned next steps

1. Validate the landing page and responsive layout.
2. Add Supabase authentication and a secure per-user subscription schema with Row Level Security.
3. Build real subscription CRUD, recurring cost calculations and dashboard data.
4. Add reminders with an appropriate backend scheduler.
5. Integrate Premium billing only after server-side entitlement verification is in place.

Do not put Supabase service-role keys, payment secrets, or other private credentials in this public repository.
