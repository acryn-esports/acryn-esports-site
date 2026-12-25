# ACRYN ESPORTS — Frontend Preview Package

Premium responsive React/Vite frontend for ACRYN ESPORTS. This package focuses on the complete front-end experience before Firebase/backend and payment integration.

## Run locally
1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Run `npm run dev`.

## Frontend features
- Premium dark/crimson responsive home page and navigation.
- Login and signup preview flows (local demo identity only; no real authentication).
- Player dashboard and profile screens.
- Public games catalogue; admin can add, edit and delete games in preview mode.
- Public tournaments catalogue; admin can add, publish/unpublish and delete preview listings.
- Public leaderboard with rankings, player names, points, wins, matches and game filters.
- Admin leaderboard points editor; public ranking re-sorts by points.
- Admin player directory preview.
- Support centre with FAQs editable by admin.
- Support request form and local ticket list.
- Editable support email and contact display name.
- Admin-only business dashboard with revenue/expense ledger and profit/loss calculations.
- Privacy and terms information pages.

## Preview data and limitations
- Preview login/signup stores a demo identity in this browser only. It is not authentication.
- Admin preview is intentionally accessible without login in this frontend phase. It is not secure and must not be deployed publicly as-is.
- Admin edits, FAQ content, support tickets, leaderboard scores, contact settings and business records use this browser's localStorage. They do not sync across devices or users.
- Player and leaderboard entries are sample records until real player accounts and match results are connected.
- Firebase Authentication, Firestore persistence, server-side admin authorization and payment gateway are deliberately deferred to the next phases.
- No real-money deposits, withdrawals, cash wallet or payment processing is included.

## Next phases
1. Firebase Authentication and Firestore data persistence.
2. Verified admin roles, server-side validation and secure admin operations.
3. Payment gateway integration after the appropriate account/provider requirements are met.
4. Final user testing (deferred as requested).

## Additional admin frontend tools
- Results manager for publishing and removing match result summaries.
- Site settings editor for brand details, support email, social URLs and announcement-banner preferences.
- Local preview data backup export/import and reset tools.

The added tools remain browser-local preview features. Run `npm install` and `npm run build` on a machine with package registry access before deployment.

