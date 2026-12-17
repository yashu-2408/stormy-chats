# LinguaRoom

A private, mobile-first multilingual group chat for up to seven people. Members use administrator-issued IDs and passwords. English, Arabic, Turkish and Simplified Chinese are supported. Messages stay in their original language; translation happens only when someone presses **Translate**.

## Features

- Administrator login restricted to the allowlisted email.
- Admin-generated member IDs, profile names and secure one-time passwords.
- Admin can reset passwords and enable/disable member accounts.
- Persistent Supabase Auth sessions: users stay signed in on the same browser/device until they sign out, their session expires, or access is revoked.
- Installable Progressive Web App (PWA) with a home-screen icon and standalone display.
- Realtime group chat and on-demand MyMemory translation.

## Stack

- Static HTML/CSS/JavaScript (no build step)
- Supabase Auth, Postgres, Row Level Security, Realtime and a protected Edge Function
- MyMemory community translation endpoint

## Administrator setup

1. Open the deployed site.
2. Under **Administrator access**, enter `pandanoob2436@gmail.com` and choose **Create admin account**.
3. Set a strong password (at least 10 characters). If Supabase asks for email confirmation, confirm the message sent to that inbox.
4. Sign in using the administrator email and password.
5. Use **Member management** to generate each person's ID and password. Share each set privately.

The admin allowlist is stored server-side. Member accounts are created through a protected Edge Function; no service-role or secret API key is present in browser code. Member IDs are mapped to internal non-deliverable email identifiers for Supabase password authentication.

## PWA installation

- **Android / Chrome:** open LinguaRoom and choose **Install app** if the browser offers it, or use the browser menu → Install app / Add to Home screen.
- **iPhone / iPad:** open in Safari → Share → Add to Home Screen.

The PWA caches its app shell. An internet connection is still required for sign-in, messages and translation.

## Deploy to Netlify

1. Sign in to Netlify and choose **Add new site → Import an existing project**.
2. Connect GitHub and select `yashu-2408/stormy-chats`.
3. Set production branch to `jules-853480271151410881-330c4ef3`.
4. Leave build command empty and set publish directory to `.`.
5. Deploy and use the generated `.netlify.app` URL.

No laptop or local build is required. New commits to the selected branch can trigger redeploys.

## Privacy and free-tier notes

- Supabase's publishable key is used in the browser; the secret/service-role key stays in Edge Function environment variables.
- Database policies restrict room and message access to current room members. Admin actions additionally check the authenticated email against the server-side allowlist.
- Disabling a member removes their room membership and bans the Auth account. Existing access tokens may remain cached until expiry, but room membership is checked by database policies.
- This is not end-to-end encrypted messaging; the hosted database administrator can access stored messages.
- Text sent for translation is sent to MyMemory, a third-party community service with usage limits. Avoid translating sensitive content.
- Supabase and Netlify free tiers have limits and terms that can change.

