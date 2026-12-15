# ACRYN ESPORTS

**Compete. Rise. Dominate.**

ACRYN ESPORTS is an esports tournament website project with a
public-facing site, player experience, and administration area.

> **Project status:** This README describes the intended project
> structure and setup. Features that depend on a configured backend,
> database rules, deployed functions, or production authentication must
> be tested and completed before the site is treated as
> production-ready.

## 1. Project areas

-   **Public website:** Home, games, matches, tournaments, leaderboard,
    offers, announcements, support, contact, privacy, and terms.
-   **Player area:** Account/profile, gaming identity, match
    registrations, team details, match history, and notifications.
-   **Admin area:** Manage games, matches, tournaments, players,
    results, offers, announcements, FAQs, support tickets, and site
    content.

The admin area must be protected by verified administrator permissions.
Hiding an admin link in the interface is not security.

## 2. Design conventions

-   Brand: **ACRYN ESPORTS**
-   Visual direction: dark esports interface with crimson/red accents.
-   Login heading: **Enter the Arena.**
-   Signup heading: **Join the Squad.**
-   Keep layouts responsive across phones, tablets, and desktop screens.

## 3. Local setup

1.  Extract the project files into one project folder.
2.  Open the folder in your code editor.
3.  Identify the main HTML entry point (commonly `index.html`) and the
    JavaScript/CSS files it references.
4.  If the project uses JavaScript modules or Firebase, run it through a
    local development server rather than opening the HTML file directly.
5.  Check the browser developer console for missing files, JavaScript
    errors, and failed network requests.

A simple static server can be used for a plain HTML/CSS/JavaScript
project. If a package manifest is included, follow its scripts and
dependencies instead.

## 4. Firebase setup (only if Firebase is used)

1.  Create or select the correct Firebase project.
2.  Register the web app in Firebase Console.
3.  Add the project's web configuration to the designated configuration
    module or environment setup. Do not paste private service-account
    credentials into browser code.
4.  Enable only the authentication providers the application actually
    uses.
5.  Create the required Firestore collections and indexes based on the
    application's data model.
6.  Write and test Firestore Security Rules before allowing real users.
7.  If Cloud Functions are used, deploy and test them separately.
8.  Configure authorized domains for local development and the
    production website.

Firebase web configuration values identify the project but do not
replace security rules. Never place service-account keys, private API
secrets, or admin credentials in frontend files or a public repository.

## 5. Match and team behaviour

The intended match formats are:

-   **Solo:** one registered player.
-   **Duo:** bring a teammate or join a random duo.
-   **Squad:** bring a squad or join a random squad.

Match registration, capacity limits, team assignment, result publishing,
and room-detail access must be validated by trusted backend logic. Do
not rely only on browser-side checks.

Room IDs and passwords are private match information. They must only be
readable by players who are registered and eligible for that specific
match. Never publish them in public pages, global announcements, or
unrestricted database documents.

## 6. Admin and player security

-   Enforce admin permissions on the server/backend, not just in the UI.
-   Validate every write operation and user-supplied value.
-   Restrict each player to their own private profile and registration
    data, except for information intentionally made public.
-   Do not expose room credentials or private player data to other
    users.
-   Test access rules with both an ordinary player account and an
    administrator account.

## 7. Before deployment

-   Test every navigation item, button, form, and responsive layout.
-   Test sign-up, sign-in, sign-out, password recovery (if enabled), and
    session handling.
-   Test admin-only routes and backend permissions.
-   Test match capacity, duplicate registration prevention, and team
    assignment.
-   Verify that match notifications and room details reach only eligible
    players.
-   Review privacy policy, terms, contact details, and support
    workflows.
-   Remove demo data and test credentials.
-   Confirm that no secrets or private credentials are committed to the
    repository.
-   Check browser console and hosting logs for errors.

## 8. Important production note

A frontend-only or browser-storage demo cannot provide secure multi-user
authentication, shared live registrations, reliable random team
assignment, or private cross-device notifications. Those features
require a properly configured backend and tested access rules.

Do not collect or process real-money entry fees, deposits, withdrawals,
or payments through an unfinished demo. Any future payment functionality
requires appropriate adult oversight, legal review, and approval from
the payment provider and relevant authorities.

## 9. Troubleshooting

-   **Blank page:** Check the browser console and confirm all referenced
    files exist at the expected paths.
-   **Module/import error:** Run the site through a local server and
    verify import paths.
-   **Firebase connection error:** Check the project configuration,
    enabled providers, authorized domains, and network requests.
-   **Permission denied:** Review authentication state and database
    security rules; do not solve this by making private data public.
-   **Admin page accessible to players:** Fix backend authorization
    before deployment.

## 10. Project maintenance

Keep this README updated whenever setup steps, Firebase services,
environment variables, routes, or deployment procedures change. Document
actual implemented behaviour rather than marking planned features as
complete.

------------------------------------------------------------------------

**ACRYN ESPORTS --- Compete. Rise. Dominate.**
