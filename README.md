# ZagShot

ZagShot is a Kotlin Android app that helps Gonzaga University students explore campus through daily photo challenges. Each prompt gives students a reason to visit a landmark, find a new spot, or check out a campus activity.

## Features

- **Daily challenge** displays the prompt scheduled for the current date.
- **Hints** let students reveal a clue when they need help with a challenge.
- **Calendar and photo history** let students browse past dates and revisit saved photos.
- **Map view** displays the location associated with a photo entry using Google Maps.

## Run locally

1. Open the repository root in Android Studio.
2. Install Android SDK 37 through SDK Manager and sync the Gradle project. The Gradle wrapper is included, and the project configures Java 25 for the Gradle daemon.
3. Select the `app` run configuration and launch it on an Android emulator or device running API 24 or later. Use a device or emulator with Google Play services to try the map.

Prompts are tied to specific dates in the bundled data. If today has no prompt, use the in-app calendar to browse the bundled photo history.

## Project structure

- [Kotlin source](app/src/main/java/com/zybooks/zagshot/) contains the challenge, hint, calendar, settings, and date-detail screens.
- [Bundled assets](app/src/main/assets/) contain the dated prompts and sample photo history.
- [Android layouts](app/src/main/res/layout/) define the app screens.

## Contributors

ZagShot is a team project maintained by **TooMuchCreativeFreedom**, with contributions from **Braden Calme** and **Aiden Munger**.
