# Club Operations Dashboard

I built this dashboard for my club to manage events, attendance, points, committee workspaces, member access, channel posts, contacts, meeting notes, archives, and inventory. After building it for my club, I created this generalized, data-free version so other clubs and community organizations can adapt it. It uses placeholder Firebase configuration and includes deployment guidance and a Firestore rules baseline.

## Before you deploy

This copy is intentionally separated from the original organization dashboard. It does not include that project's Firebase project selection file or application data. The Firebase settings in `index.html` are placeholders. Create a new Firebase project and configure it before using the app; do not point this template at another organization's live project.

## Setup overview

1. Create a Firebase project and register a web app.
2. Enable Google sign-in in Firebase Authentication and add your deployment domain to its authorized domains.
3. Set your Firebase web-app values in the `firebaseConfig` object in `index.html`.
4. Create a `members/{email}` document for the first administrator in Firestore with `email`, `name`, `role: "admin"`, `active: true`, `committees`, and `addedAt` fields. The document ID and email must match the administrator's Google account exactly.
5. Review and deploy Firestore rules for your organization's roles and collections before adding real data. Do not deploy permissive test rules.
6. Serve the folder over HTTPS or from localhost. A local static server is required for Firebase Auth and the service worker; opening the HTML directly as a `file://` URL is not supported.

## Privacy and security

- Never commit member records, contact lists, event exports, Firebase Admin SDK keys, service-account files, or `.firebaserc` values from a real organization.
- Firebase web API keys are client identifiers, not authorization controls. Authentication, Firestore Security Rules, and App Check configuration provide the security boundary.
- The first administrator is provisioned manually in Firestore; there is no open self-registration or automatic privilege grant.
- Use a separate Firebase project for development and production, and test rules with the Firebase Emulator Suite before deployment.
- The dashboard stores operational records in Firestore. Do not enter sensitive personal or financial data unless your organization has approved the required access, retention, and privacy controls.

## Customization

- Replace the generic SVG logo files and update `manifest.json` to your organization’s approved name and colors.
- Update committees, point rules, and role permissions in `index.html` to match your organization.
- Review every Firestore collection read/write path and the corresponding rules before production.

## Local preview

Use any static HTTP server from this folder, then open its local URL in a browser. Configure Firebase first if you want sign-in and data features to work.
