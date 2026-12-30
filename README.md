# IBDA AI Pre-Launch Page

Single-file waitlist and early-access page for IBDA AI. Everything lives in `index.html` (HTML, CSS and JavaScript). There is no build step.

## What it does

- Waitlist: saves an email to `/waitlist`.
- Google sign-in: reserves early access at `/early_access/{uid}`.
- Feedback form: saves opinions and suggestions to `/feedback`.
- Demo mode: if the Firebase config contains `YOUR_` placeholders, nothing is saved and success screens still work for testing.

## Deploy (Vercel)

1. Keep this repo separate from the main app.
2. Import it into a new Vercel project. Framework preset: **Other**. No build command.
3. Add the Vercel domain (and custom domain) in Firebase, Authentication, Settings, Authorised domains.

## Firebase setup checklist

- [ ] Google sign-in provider enabled.
- [ ] Realtime Database rules deployed. Browsers may only create new entries in `waitlist`, `early_access` and `feedback`, and may not read anything.
- [ ] Web API key restricted by HTTP referrer in Google Cloud.
- [ ] App Check enabled before sharing the page widely.
- [ ] Test with a brand-new email on the live URL.

## Notes

- The Firebase web config in `index.html` is public by design. Never add service-account files, private keys or other secrets to this repo.
- Waitlist and feedback data are read in the Firebase console only. Nothing is shown publicly.
- Update the footer links in `index.html` if a social handle changes.

## Status

IBDA AI is in development. Everything on the page describes goals, not features that are available today.
