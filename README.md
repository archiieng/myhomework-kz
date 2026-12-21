# Homework Desk

A multilingual homework portal for private tutoring in English, mathematics and physics. The interface supports English, Russian and Kazakh.

Tutors can assign work to individual students, keep private answer keys and give feedback. Students can practise vocabulary, submit written answers or photos, and discuss assignments with their tutor.

## How it works

The static frontend uses HTML, CSS and JavaScript. Firebase Authentication handles sign-in. Firestore stores assignments, submissions, feedback, messages and compressed photos. The interface supports English, Russian and Kazakh.

## Local setup

1. Register a web app in your own Firebase project. Enable email/password authentication, create a tutor account and copy its user UID.
2. Copy `public/config.example.js` to `public/config.js`. Replace the Firebase fields with the web app configuration and set `tutorUid` to the UID from step 1.
3. Create a Firestore database in production mode. Copy `firestore.rules.example` to `firestore.rules`, replace `YOUR_TUTOR_UID` with the same UID and publish the rules in Firestore. Verify permissions with test accounts before adding real students.
4. From the repository root run `python -m http.server 8000 --directory public` (or use `py` on Windows). Open http://localhost:8000 and sign in using the tutor email and password.
5. Create a test student in the tutor dashboard. Sign in with the student ID in a separate browser session to test homework submission and feedback.

## Deployment

Upload the configured `public` folder to Netlify. The repository contains templates only. For automated deployments, supply config.js at build time before publishing. Deploy the Firestore rules separately.

Keep personal records, passwords, Firebase Admin credentials and private keys out of Git. The browser can read the deployed web configuration. Access control relies on Firebase Authentication and Firestore rules.
