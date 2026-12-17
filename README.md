# LinguaRoom

A mobile-first private group chat for up to seven people. Members choose English, Arabic, Turkish or Simplified Chinese. Messages remain in their original language; readers press **Translate** only when they want a translation.

## Stack

- Static HTML/CSS/JavaScript (no build step)
- Supabase Auth (anonymous guest sessions), Postgres and Realtime
- MyMemory community translation endpoint for on-demand translation

## Supabase setup

This repository is already wired to the dedicated Supabase project created for LinguaRoom. The browser uses the project's **publishable** key only; never place a service-role or secret key in frontend code.

The database schema, room-creation/join functions, row-level security policies and Realtime publication are managed in Supabase migrations. Anonymous sign-ins must be enabled in the Supabase dashboard under **Authentication → Sign In / Providers → Anonymous** (wording may vary). If guest sign-in is disabled, the app will show a connection error.

## Deploy to Netlify

1. Sign in to Netlify and choose **Add new site → Import an existing project**.
2. Connect GitHub and select `yashu-2408/stormy-chats`.
3. Set the production branch to `jules-853480271151410881-330c4ef3`.
4. Leave the build command empty and set the publish directory to `.` (the repository root).
5. Deploy. Netlify will provide a shareable `.netlify.app` URL.

There is no build step and no laptop/local installation is required. Future commits to the selected GitHub branch can trigger automatic redeploys.

## How it works

- Create a room and share its 12-character invite code with your group.
- Guests choose a display name and language; no email or phone number is requested.
- Room capacity is enforced by a database function, not just by the browser.
- Row-level security limits room, member and message access to authenticated room members.
- Messages are live-updated through Supabase Realtime.
- Translation runs only after someone presses **Translate**. The original message is retained.

## Free-tier and privacy notes

- The project was created with a quoted project cost of $0/month. Supabase and Netlify free tiers have usage limits and terms that can change; usage beyond free allowances may require a paid plan.
- MyMemory is a free community translation service with rate limits and no availability guarantee. Text selected for translation is sent to that third-party service. Do not use it for sensitive or confidential messages.
- Invite codes are bearer credentials. Share them only with the intended group.
- This is a private small-group chat with database access controls, **not** end-to-end encrypted messaging. Supabase administrators can access hosted data.
- Anonymous guest identity is tied to the browser's stored session. Clearing browser data may create a new guest identity.

## Local preview

Open `index.html` through any static web server. The app loads Supabase JS from a CDN and requires an internet connection.
