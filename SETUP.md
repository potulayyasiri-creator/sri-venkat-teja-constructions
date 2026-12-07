# Sri Venkat Teja Constructions — Starter App

This is a starter, not a finished production management system.

## What is included
- Firebase Email/Password login
- Reads `/users/{auth UID}` profile and checks `role` is `owner` or `supervisor`
- Responsive starter dashboard with planned modules

## Important
- Firebase web config is public client configuration; never put passwords or service-account private keys in this app.
- Do not create supervisor Auth accounts from browser code. Add a trusted backend (for example, Firebase Cloud Functions using Admin SDK) to provision accounts securely.
- The current dashboard modules are placeholders. Measurements, attendance, salary, advances, expenses, reports, photo upload, and edit/delete workflows still need implementation and testing.
- Test Firestore rules in Firebase Emulator / Rules Playground before production use. Keep database rules restrictive.
- Hosting requires deployment (Firebase Hosting or another static host); downloading this ZIP does not publish the website.

## Owner profile
The Firebase Authentication user's UID must match the document ID at `/users/{UID}`.
That document should contain `uid` (string, same UID) and `role` (string, `owner`).
Never share the password in chat.
