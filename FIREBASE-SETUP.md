# Firebase connection checklist

- Create Firebase project and register Web App.
- Add `.env.local` values; never commit secrets.
- Enable Email/Password Authentication; configure authorized domains.
- Create Firestore database and deploy `firestore.rules` and indexes.
- Install Firebase CLI and deploy Cloud Functions.
- Set admin custom claims only with trusted Admin SDK and adult-managed access.
- Test signup, sign-in, profile ownership, public reads, admin denial for normal accounts, admin game/tournament creation, support ticket creation and support config update.
- Configure App Check, billing alerts, backups, logs and domain restrictions before public release.

Firebase project settings must be supplied by the project owner; this source code cannot connect to their Console or deploy without authorized project access.

