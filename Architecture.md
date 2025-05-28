The app follows a three-layer architecture:

1. **UI Layer**: Android Activities and RecyclerView adapters handle user interactions.
2. **Network Layer**: Uses Volley 1.2.1 to perform HTTP JSON requests to `https://www.googleapis.com/books/v1/volumes`. ([Google GitHub][5])
3. **Persistence Layer**: A subclass of `SQLiteOpenHelper` manages a local SQLite database to store favorite books. ([Android Developers][6])

A typical **search‐and‐save** sequence is:

* User enters a query → Volley queues an HTTP request → JSON is parsed into `Book` model objects → results displayed in RecyclerView → user taps “Save” → `Book` is inserted into SQLite.

---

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
