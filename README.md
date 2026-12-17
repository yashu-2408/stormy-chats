# LinguaRoom

A mobile-first private group chat for up to seven people. Members choose English, Arabic, Turkish or Simplified Chinese. Messages stay in their original language; readers press **Translate** only when they want a translation.

## Stack
- Static HTML/CSS/JavaScript (no build step)
- Firebase Anonymous Authentication + Realtime Database for live group chat
- MyMemory community translation endpoint for on-demand translation (free service, rate-limited and not guaranteed)

## Firebase setup (free Spark plan)
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web App and copy its Firebase config.
3. In **Authentication → Sign-in method**, enable **Anonymous**.
4. In **Realtime Database**, create a database and choose a nearby region.
5. Paste the database rules from `database.rules.json` into Realtime Database → Rules and publish.
6. Open the site, paste the Web App config when prompted, and connect.

The web config is intended to be public in browser apps. Database rules are essential; do not use open test-mode rules.

## Deploy
This is a static site. Import this repository into Cloudflare Pages (Free), set the build command to empty / none and the output directory to `/`. The entry point is `index.html`. No laptop or local build is required once GitHub and Cloudflare are connected.

## Important limits
- Firebase's free tier has usage quotas. A small group of seven should be modest, but free quotas are not unlimited.
- Translation uses MyMemory's public community endpoint. It has usage limits, may be unavailable, and should not be used for sensitive conversations. No paid API key is included.
- The invite code is a bearer secret. Share it only with the intended group. The included simple rules restrict access to authenticated Firebase users, but this first version is an MVP, not an end-to-end encrypted messenger. Do not use it for confidential information.
- Room capacity is checked by the client in this MVP; it is suitable for a trusted small group, not adversarial/public use.

## Database rules
The rules file allows authenticated users to access room records. Anonymous auth prevents unauthenticated database access; invite codes should be kept private. For a hardened production deployment, add server-enforced membership and capacity checks before inviting users.
