# Barter App — Requests and Tabs — PRO-C78

An Expo barter app with a welcome screen and tab navigation for browsing and submitting exchange requests. The request flow writes to `exchange_requests`.

## Local setup

Use a Node.js and Expo toolchain compatible with the checked-in Expo SDK **36**. A current Expo Go client may require the project to be upgraded before it can load.

Set up your own Firebase project and update [config.js](config.js) for the services used by the app. Enable email/password authentication for the sign-in flow. The source uses these Firestore collections: `exchange_requests`, `users`.

Run from the repository root.

```sh
npm install
npm start
```

## Source guide

- [App.js](App.js) is the app entry point.
- [package.json](package.json) lists the Expo, React Native and related dependencies.
- Screens and navigation: [screens/Exchange.js](screens/Exchange.js), [screens/HomeScreen.js](screens/HomeScreen.js), [screens/WelcomeScreen.js](screens/WelcomeScreen.js).
