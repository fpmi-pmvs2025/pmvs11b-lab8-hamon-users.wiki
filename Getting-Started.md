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
