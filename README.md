# Pastel Diet

An offline diet tracker for **Android and iPhone**, built with Expo (React Native) from one codebase. Everything is stored on the phone (AsyncStorage on Android, the browser's local storage on iPhone). There's no account, no server, and no internet needed after the first open.

| Phone | How you get it | Cost |
|---|---|---|
| Android | Install the `.apk` from the repo's Releases | Free |
| iPhone | Open the web app in Safari → Share → **Add to Home Screen** | Free |
| iPhone (App Store / TestFlight version) | `eas build -p ios` + Apple Developer account | $99/year |

## Features
- **One-time onboarding:** name, age, height, weight, city/country/timezone, native place, daily targets (protein, carbs, fiber, fats, sugars, sodium, water, vitamin C, iron, calcium, potassium) and the foods you regularly eat. It's saved locally and never asked again.
- **Smart 7-day diet chart:** built from your foods and your culinary region (detected from your native place). Portions are scaled toward your protein and carb targets. Every item can be edited: change grams, swap the food, move an item to another day, swap a whole meal between days, add or remove items, or rebuild the whole week.
- **Bundled nutrition database:** 144 Indian and international foods, per 100 g plus a standard serving. Covers 12 nutrients: kcal, protein, carbs, fat, fiber, sugar, sodium, water, vitamin C, iron, calcium and potassium. You can add your own foods too.
- **Home screen:** a time-of-day greeting in your saved timezone (Good Morning / Afternoon / Evening, Name) and three ways to log a meal:
  1. **Eat as planned:** log the scheduled meal for today in one tap, or use **Tweak** to change portions first.
  2. **Eat by mood:** pick any food that appears anywhere in your diet chart.
  3. **Cheat meal:** search the whole database, or use **Quick estimate** to type rough macros by hand (and optionally save the food for next time).
- **Water tracker:** +250 ml, +500 ml and Undo.
- **Stats:** pastel progress bars for consumed vs target. Sugar and sodium are treated as limits and turn pink when you go over. Also shows vitamins and minerals, a timeline of every log with its macros (tap ✕ to delete one), and a day-by-day history with ‹ › arrows and a History list.

## Project structure
```
App.js                      tab shell (Today / Plan / Stats / Me) + onboarding gate
src/theme.js                black & white + pastel palette, type scale
src/storage.js              local database layer + schema (AsyncStorage keys)
src/store.js                app state: profile, plan, logs, water, custom foods
src/nutrition.js            nutrient math, targets, timezone-aware date/greeting helpers
src/planner.js              region detection + 7-day plan generator
src/data/foods.js           bundled nutrition table (per 100 g)
src/components/ui.js        Card, Btn, Chip, Field, Bar, Sheet, Stepper
src/components/food.js      FoodPicker, PortionSheet, QuickEntry, NutriLine
src/screens/Onboarding.js   first-launch setup (also exports TargetsForm, FoodSelector)
src/screens/Home.js         greeting, 3 logging modes, water
src/screens/Plan.js         editable diet chart
src/screens/Stats.js        daily dashboard + history
src/screens/Profile.js      edit details, targets, foods; erase data
src/confirm.js              yes/no dialogs that work on Android and iPhone web
public/                     iPhone home-screen app: index.html, manifest, offline service worker, icons
.github/workflows/build.yml  cloud build of both versions (no laptop needed)
```

## Option A: Build both on GitHub (no laptop, works from a phone)
1. Push this folder to a GitHub repo, on the `main` branch.
2. One-time setting: repo **Settings → Pages → Source: GitHub Actions**.
3. Every push runs **Actions → Build apps** (about 10–15 minutes). You can also start it by hand with **Run workflow**. It builds two things:
   - **iPhone:** the web app goes live at `https://<your-username>.github.io/<repo-name>/`. Open that link in **Safari**, tap **Share → Add to Home Screen**, then launch it from the icon. It opens full-screen like a normal app and works offline after the first open.
   - **Android:** open the repo's **Releases** and download `PastelDiet-<n>.apk`. It downloads as a plain APK file, not a zip. Open it and allow "Install unknown apps" when it asks. (Android can also use the web link if you prefer.)

**iPhone data note:** your logs live in that home-screen app's storage on the phone. If you delete the home-screen icon, your data is deleted with it. Always open the app from the icon, not from a Safari tab, because the two have separate storage.

## Option B: Build on a computer
You need Node 20+, JDK 17 and the Android SDK (installing Android Studio gives you the SDK).
```bash
npm install
npx expo start                 # test: open in "Expo Go" on an Android phone by scanning the QR code
npx expo prebuild --platform android
cd android
./gradlew assembleRelease      # Windows: gradlew.bat assembleRelease
# APK: android/app/build/outputs/apk/release/app-release.apk
```
The release build is signed with the default debug key. That's fine for installing on your own phone and sharing with friends, but not for the Play Store.

## Option C: Expo cloud build (EAS), including a native iPhone app
```bash
npm install -g eas-cli
eas login
eas build -p android --profile preview   # eas.json is already set to produce an .apk
eas build -p ios --profile production    # needs an Apple Developer account ($99/year); then: eas submit -p ios → TestFlight
```
Testing on an iPhone without building: install **Expo Go** from the App Store, run `npx expo start` on a computer, and scan the QR code with the iPhone camera.

## Notes
- Nutrition values are approximations based on IFCT 2017 and USDA data. Home recipes vary.
- To add more foods permanently, add a row to `src/data/foods.js`. The row layout is documented at the top of that file.
- **Me → Erase all data** wipes the phone's copy and restarts onboarding.
