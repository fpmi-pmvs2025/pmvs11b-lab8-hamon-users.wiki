The local SQLite database has a single table, **Books**, defined as follows: ([Android Developers][6])

| Column          | Type    | Constraint  | Description                    |
| --------------- | ------- | ----------- | ------------------------------ |
| `previewLink`   | TEXT    | PRIMARY KEY | Unique identifier & lookup key |
| `title`         | TEXT    |             | Book title                     |
| `subtitle`      | TEXT    |             | Book subtitle                  |
| `authors`       | TEXT    |             | Comma-separated author names   |
| `publisher`     | TEXT    |             | Publisher name                 |
| `publishedDate` | TEXT    |             | Publication date               |
| `description`   | TEXT    |             | Book summary                   |
| `pageCount`     | INTEGER |             | Number of pages                |
| `thumbnail`     | TEXT    |             | URL of cover image             |
| `infoLink`      | TEXT    |             | Google Books info link         |
| `buyLink`       | TEXT    |             | Purchase link                  |

The `SQLiteOpenHelper` subclass handles `onCreate()` and `onUpgrade()` callbacks automatically. ([Android Developers][6])

---

[1]: https://docs.github.com/communities/documenting-your-project-with-wikis/about-wikis?utm_source=chatgpt.com "About wikis - GitHub Docs"
[2]: https://github.com/fpmi-pmvs2025/pmvs11b-lab8-hamon-users "GitHub - fpmi-pmvs2025/pmvs11b-lab8-hamon-users: pmvs11b-lab8-hamon-users created by GitHub Classroom"
[3]: https://developer.android.com/studio/install?utm_source=chatgpt.com "Install Android Studio | Android Developers"
[4]: https://developers.google.com/books/docs/v1/getting_started?utm_source=chatgpt.com "Getting Started | Google Books APIs"
[5]: https://google.github.io/volley/?utm_source=chatgpt.com "Volley overview - Google"
[6]: https://developer.android.com/training/data-storage/sqlite?utm_source=chatgpt.com "Save data using SQLite | App data and files - Android Developers"
[7]: https://developers.google.com/books/docs/v1/using?utm_source=chatgpt.com "Using the API | Google Books APIs"
[8]: https://plantuml.com/class-diagram?utm_source=chatgpt.com "Class diagram | plantuml.com"
[9]: https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project?utm_source=chatgpt.com "Contributing to a project - GitHub Docs"
[10]: https://stackoverflow.com/questions/29808199/error-running-android-gradle-project-sync-failed-please-fix-your-project-and-t?utm_source=chatgpt.com "Error running android: Gradle project sync failed. Please fix your ..."