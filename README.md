# MCAN MLDS 2026 Transportation Tracker

A mobile-friendly participant registration page and private chairman dashboard with opt-in live GPS sharing.

## Important
This is a deployable starter website, not an already hosted live service. To make tracking work across different phones, connect it to a Firebase project and publish it over HTTPS. The chairman must use the same email address in Firebase Authentication and in `firestore.rules`.

## 1. Create Firebase project
1. Visit https://console.firebase.google.com/ and create a project (e.g. `mcan-mlds-2026`).
2. Add a Web App and copy its Firebase configuration.
3. In Authentication > Sign-in method, enable **Anonymous** and **Email/Password**.
4. In Firestore Database, create a database.
5. The Firebase web configuration from your registered web app has already been added to `index.html`.
6. The provided `firestore.rules` already restricts the all-participant dashboard view to `abdullahiusmanabdullahi01@gmail.com`. Publish these rules in Firestore > Rules.
7. In Firebase Authentication, add the chairman's email/password account.

## 2. Publish the website
Use Firebase Hosting:
1. Install Node.js, then install Firebase CLI: `npm install -g firebase-tools`
2. In this folder run `firebase login`
3. Run `firebase init hosting` and select the Firebase project. Set the public directory to `.` and configure as a single-page app: No.
4. Deploy with `firebase deploy --only hosting`.
5. Share the participant URL with members. Share the private dashboard URL only with the chairman: `https://YOUR-SITE.web.app/?admin=1`

You can also host the files on another HTTPS static host, but Firebase configuration and Firestore rules must still be set up.

## 3. How to use
- Participants open the main website, complete registration, and tap **Start live location** when they begin travelling.
- They must allow location permission and keep the page open. Some phones pause browser GPS when the screen is locked or battery saver is active.
- Participants can pause sharing or tap **I have arrived in Kano**.
- The chairman opens `/?admin=1`, signs in, and views the map and participant register.

## Privacy and safety
- GPS sharing is opt-in; registration alone does not activate tracking.
- Explain the purpose and retention period to participants before collecting information.
- Restrict chairman credentials. Never publish the chairman password or share the dashboard URL publicly.
- Location availability depends on GPS, mobile data, browser permissions, and device power settings. This is not an emergency or guaranteed continuous tracking service.
- Review applicable privacy requirements before launch. Consider deleting participant records after the event.
- The included Firestore rules let each signed-in participant access their own record and the configured chairman access all records. For a production deployment, consider stricter field validation, rate limits, audit logs, and a dedicated administrator role.
