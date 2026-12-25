# ACRYN ESPORTS — Frontend phase

This package is the frontend-only phase. Firebase/backend and payment gateway wiring are intentionally deferred.

## Included frontend areas
- Premium public home page and responsive navigation
- Login and signup screens (authentication requires the later Firebase connection)
- Player dashboard and profile screens
- Games catalogue; admin can add, edit and delete preview game entries
- Tournament catalogue; admin can add, publish/unpublish and delete preview tournament entries
- Match Control: create match listings with game, Solo/Duo/Squad, own-team/random-team mode, player slots and schedule
- Player match-registration preview with teammate gaming-name/ID details for own Duo/Squad
- Match-specific Room ID/password editor and match-linked notification preview
- Announcements & Offers admin composer and player notification centre
- Minecraft starter catalog entry; admins can add any other game title and modes from the panel
- Player gaming name displayed beneath ACRYN branding with animated red glow
- Public leaderboard with filters and rank styling; admin preview can adjust points
- Support centre with FAQs editable by admin; support form saves preview tickets locally
- Admin contact settings editable in the browser preview
- Admin-only business dashboard with revenue/expense entries and profit/loss calculations
- Admin player directory preview
- Privacy and terms information pages

## Important preview limitations
- Admin preview is intentionally accessible without authentication during this frontend-only phase. It is NOT secure for public deployment. Restore Firebase Authentication and verified admin-role checks before publishing.
- Admin edits, matches, local registrations, room details, notifications, offers, FAQs, tickets, leaderboard changes, contact settings and business entries use this browser's localStorage only. They do not sync between devices or users. Firebase persistence will be added in the backend phase.
- Login/signup screens are present, but real account creation and sign-in require Firebase configuration.
- Leaderboard and player records are sample display data until actual match results and player accounts are connected.
- No real-money payments, deposits, withdrawals, or cash wallets are included.
- Match registrations are demonstrations only; no real paid slots are reserved. Room credentials must not be entered until match-specific server authorization is implemented.
- Push notifications, cross-device synchronization, random team allocation across multiple users and secure team verification require the Firebase/backend phase.

## Additional frontend controls added in this revision
- Results manager: create, publish and remove match result summaries.
- Site settings: edit brand text, support email, social URLs and optional announcement banner settings.
- Data tools: export/import an ACRYN local-preview JSON backup and reset local preview data with confirmation.
- Admin navigation now includes Results & disputes, Site settings and Data tools sections.

## Still intentionally outside this frontend-only phase
- Cross-device/player sync, verified login, role enforcement and private room access are not possible with local browser storage alone.
- Random team allocation across different players requires a shared backend; the frontend can only preview the selection workflow.
- This archive has had JSX/JavaScript transpile syntax checks. A full dependency install and production build could not be completed in this environment, so do not treat it as a production release until it is built and tested locally.

