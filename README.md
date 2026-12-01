# Weight Loss Tracker

An Expo and React Native app for logging weight, nutrition, activity and sleep. The history view brings daily entries together, and React Native AsyncStorage keeps them on the device between sessions.

## Run locally

With Node.js 20 or later, run these commands from the repository root.

```sh
npm install
npm start
```

The Expo CLI prints the available launch options. The tracking form, history view and storage logic are in [App.js](App.js).

## Build an Android APK

Sign in to Expo and start the EAS build from the same directory.

```sh
npx eas login
npm run build:apk
```

The preview profile selects an APK for internal distribution. When the build finishes, use the EAS build link to install it on an Android device. [Build profiles](eas.json) · [Project scripts](package.json)
