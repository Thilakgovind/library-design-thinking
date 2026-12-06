# StudySpot SRM

Campus study-space booking prototype built with React, Vite and Firebase. The app has a Google sign-in screen and stores user profile, credit and reservation-related data through Firebase. The public sign-in page was checked; live seat availability and booking were not tested in this review.

**[Open StudySpot SRM](https://studyspot-srm.web.app/)**

## Project map

| Area | Where to start |
| --- | --- |
| Screens and navigation | `src/App.jsx` |
| Google sign-in and Firebase setup | `src/firebase` |
| Backend functions | `functions/` |
| Database access rules | `firestore.rules` |
| Hosting configuration | `firebase.json` |

## Run locally

Use a Node version supported by the Vite dependency in `package.json`.

```sh
npm ci
npm run dev
npm run lint
npm run build
```

The local interface does not make booking data available without a working Firebase setup and an authorized account. Use a separate Firebase project for experiments. Running the local commands does not deploy anything.
