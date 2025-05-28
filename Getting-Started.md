### Prerequisites

1. **Android Studio Arctic Fox (2020.3.1) or later**, with the Android SDK installed and configured on your machine. ([Android Developers][3])
2. **Java Development Kit (JDK) 11** or higher.
3. A **Google Books API key** (for unauthenticated, public book searches). Store this in `app/local.properties` as `GOOGLE_BOOKS_API_KEY`. ([Google for Developers][4])

### Installation

```bash
git clone https://github.com/fpmi-pmvs2025/pmvs11b-lab8-hamon-users.git   # clone the repo :contentReference[oaicite:6]{index=6}
cd pmvs11b-lab8-hamon-users
```

1. Open the project in Android Studio and click **Sync Project with Gradle Files**. ([Android Developers][3])
2. Ensure your `GOOGLE_BOOKS_API_KEY` is set and rebuild the project.

### Running Tests & App

```bash
./gradlew test        # run unit tests
./gradlew installDebug  # install the debug APK on your connected device/emulator
```

---

[1]: https://docs.github.com/communities/documenting-your-project-with-wikis/about-wikis "About wikis - GitHub Docs"
[2]: https://github.com/fpmi-pmvs2025/pmvs11b-lab8-hamon-users "GitHub - fpmi-pmvs2025/pmvs11b-lab8-hamon-users: pmvs11b-lab8-hamon-users created by GitHub Classroom"
[3]: https://developer.android.com/studio/install "Install Android Studio | Android Developers"
[4]: https://developers.google.com/books/docs/v1/getting_started "Getting Started | Google Books APIs"
[5]: https://google.github.io/volley/ "Volley overview - Google"
[6]: https://developer.android.com/training/data-storage/sqlite "Save data using SQLite | App data and files - Android Developers"
[7]: https://developers.google.com/books/docs/v1/using "Using the API | Google Books APIs"
[8]: https://plantuml.com/class-diagram "Class diagram | plantuml.com"
[9]: https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project "Contributing to a project - GitHub Docs"
[10]: https://stackoverflow.com/questions/29808199/error-running-android-gradle-project-sync-failed-please-fix-your-project-and-t "Error running android: Gradle project sync failed. Please fix your ..."