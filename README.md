# Mystery Mates — The Clocktower Case

A family-friendly, 2D cooperative browser escape-room game.

## Safety
- No graphic violence, weapons, adult content, voice/video chat, photos, accounts, or location access.
- Team chat uses preset phrases only; players cannot send arbitrary text or links.
- Nicknames are limited to 12 characters. Do not use real names or personal details.
- Share room codes only with people you know. Leave if uncomfortable and tell a trusted adult.

## Multiplayer setup
1. Create a Supabase project (ask a parent/guardian for help if needed).
2. In Project Settings → API, copy the Project URL and anon/publishable key.
3. Replace YOUR_SUPABASE_URL and YOUR_SUPABASE_ANON_KEY in index.html.
4. Enable Supabase Realtime. Never place a service-role key in browser code.
5. Test with two devices and private room codes.

## Publishing
GitHub Pages can host the static game once the Supabase settings are configured. This repository is currently private and the site is not published yet.

## Limitations
This is an early build, not a fully moderated public service. Room codes are not passwords, puzzle progress is not permanently saved, and the game is intended for private play with trusted friends/family. Do not open it to public matchmaking without server-side validation, rate limits, reporting, moderation, and stronger room access controls.

## Local verification
The game UI and puzzle interactions were previously tested with a local mock Realtime service. A real Supabase connection and two-device test remain necessary.
