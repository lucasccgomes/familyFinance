# FamilyFinance

A personal finance web application for recording income and expenses and viewing monthly summaries. Built with React, Vite, Tailwind CSS, Firebase Authentication and Cloud Firestore.

## Local development

Requirements: Node.js 22, npm and your own Firebase project. Use a separate project and fictional data for development; do not connect to someone else's financial data.

```bash
git clone https://github.com/lucasccgomes/familyFinance.git
cd familyFinance
npm ci
cp .env.example .env.local
```

### Firebase configuration

1. Create a development project in the [Firebase console](https://console.firebase.google.com/).
2. Register a web app and copy its public configuration into the corresponding `VITE_FIREBASE_*` variables in `.env.local`.
3. In Authentication, enable Google sign-in. Add `localhost` to authorized domains if needed.
4. Create a Firestore database and publish the rules from [firestore.rules](firestore.rules) using the Rules tab of your own development project. Do not use unrestricted test-mode rules. These rules restrict each user to their own document tree.
5. Run the application:

```bash
npm run dev
```

Open the URL printed by Vite (usually http://localhost:5173). Sign in with a development Google account and use fictional financial records.

## Build

```bash
npm run build
npm run preview
```

The application requires Firebase for its authenticated features; no paid service or production deployment is required for this setup. Firebase usage is subject to the quotas and terms of your own project. Vite environment variables are visible in the browser and must never contain service account secrets. The build workflow uses nonfunctional example values and does not access a live Firebase project.

## Screenshots

![Application screenshot 1](public/screenshots/01.png)
![Application screenshot 2](public/screenshots/02.png)

## License

See [LICENSE](LICENSE).
