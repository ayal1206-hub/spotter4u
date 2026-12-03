# Training & Nutrition Planner

A personal training and nutrition web app. It tracks daily steps, workouts, weekly progress and body measurements, and it builds a weekly plan from the user's goals and body data.

**Live demo:** https://spotter4u.netlify.app

Sign-in is required to use the app, so a visitor sees the login screen and no personal data.

## Features

- **Daily tracking:** steps, workouts, and per-exercise weight and reps, with hints from the previous session.
- **Calorie target:** maintenance calories (TDEE) calculated from age, height, weight and activity level (Mifflin-St Jeor), and a weekly deficit summary.
- **Body fat estimate:** US Navy method from waist, neck and height, with a history chart.
- **Weekly review:** compares the week's training and weight trend and suggests changes.
- **Weekly weigh-in reminder:** Web Push notification every Sunday at 07:00 (Asia/Jerusalem), handled by a scheduled Netlify Function.
- **Onboarding beta (`beta.html`):** a short questionnaire (goal, sessions per week, body data, activity) that produces a calorie target and a weekly plan.

## Tech stack

- Vanilla JavaScript and HTML/CSS in a single file (`index.html`), with no build step
- Firebase Authentication (Google sign-in) and Cloud Firestore, with data stored per user
- Netlify Functions for push subscriptions and the scheduled reminder
- Netlify Blobs for storing push subscriptions
- Service Worker and the Web Push API (VAPID)

## Project structure

```
index.html            main app
beta.html             onboarding beta
sw.js                 service worker (push notifications)
netlify/functions/    subscribe.js, weigh-reminder.js
netlify.toml          Netlify configuration
```

## Running locally

```bash
npm install
npx netlify dev
```

Create a `.env` file in the project root (not committed) with:

```
VAPID_PUBLIC_KEY=...
VAPID_PRIVATE_KEY=...
VAPID_SUBJECT=mailto:you@example.com
NETLIFY_API_TOKEN=...
NETLIFY_SITE_ID=...
```

## Notes

- The Firebase web config is public by design. Access control is enforced by Firestore security rules.
- The calorie and plan calculations are general estimates and are not medical advice.

## Screenshots

_Add screenshots here: the main screen, the weekly review, the body-fat chart, and the onboarding questionnaire._
