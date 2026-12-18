# Firebase setup checklist

Use a new Firebase project for this template. Never reuse a production project or copy another organization's project configuration.

## Configure the app

1. In Firebase Console, create a project and register a Web App.
2. Enable Google as a sign-in provider under **Authentication → Sign-in method**.
3. Add the hosting domain under **Authentication → Settings → Authorized domains**.
4. Copy the web app configuration into the `firebaseConfig` object near the top of `index.html`. Keep the placeholder values in source control until you create your own project.
5. Deploy `firestore.rules` before entering data. The starter rules require an active member record; they do not enable anonymous access.
6. Create the first admin document manually in Firestore at `members/{admin-email}`. Set `email` to the same email, `name`, `role: "admin"`, `active: true`, `committees` to an array of the committee IDs in `index.html`, and `addedAt` to a timestamp.
7. Sign in with that Google account. Add other members through Team Access after confirming the deployed rules.

## App Check

App Check is optional for local preview and is not activated while `RECAPTCHA_SITE_KEY` remains the template placeholder. For production, register the web app with reCAPTCHA v3 in App Check, set its site key in `index.html`, and enforce App Check only after validating the deployment and supported clients.

## Rules review

The included Firestore rules allowlist the dashboard's known collections; unknown top-level collections are denied. Active members can read shared dashboard records, while attendance and point-claim records are limited to the member who submitted them and administrators. Members can create only their own unverified attendance record and submit pending point claims whose amounts match an existing point rule; administrators alone can verify attendance, review claims, manage membership, and write shared records. This baseline does not grant committee-lead write access, so some member-facing write controls in the UI require an administrator account. If you expand permissions, use custom claims or carefully validated member roles, test each rule with the Firebase Emulator Suite, and avoid client-controlled role escalation.
