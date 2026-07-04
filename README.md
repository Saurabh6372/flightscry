# Flightscry ✈️

Proof-of-concept UI for **Flightscry**, Skyscanner's flight-itinerary app — built for the
Skyscanner Software Engineering virtual experience (Task 3).

The app displays a hypothetical user's upcoming flight to the Hoen Archipelago using
[Backpack](https://github.com/Skyscanner/backpack-android), Skyscanner's design-system
library for Android.

<img src="screenshot.png" width="300" alt="Flightscry running on the Android emulator" />

## What's inside

- **Flight information card** — flight number (SK 1234) plus carrier and aircraft
- **Departure card** — airport code (LHR), departure time (09:45) and details
- **Arrival card** — airport code (HOE), arrival time (18:30) and details

All three are `BpkCardView`s (`cornerStyle="large"`) containing `BpkText` components with
Backpack text styles (`heading1`–`heading4`, `label2`, `footnote`), laid out inside a
`ConstraintLayout` and spaced with Backpack spacing tokens (`bpkSpacingBase`, etc.).
The app theme extends `BpkTheme` so components pick up Backpack colours and fonts.

## Tech

- Kotlin, single `MainActivity` (Empty Views Activity)
- `minSdk 33` (Android 13 "Tiramisu"), `compileSdk 36`
- Backpack Android `net.skyscanner.backpack:backpack-android:43.0.0`
- Gradle wrapper 8.14.3 / AGP 8.10.1

## Run it

```bash
./gradlew assembleDebug        # build the APK
```

Or open the project in Android Studio and hit Run. The screenshot above was taken on the
bundled emulator (Medium Phone, API 36.1).
