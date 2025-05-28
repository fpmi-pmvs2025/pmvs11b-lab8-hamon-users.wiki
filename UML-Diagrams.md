Below are examples of how to represent core components in UML using PlantUML. ([PlantUML.com][8])

### Class Diagram (Book Model & DB Helper)

```plantuml
@startuml
class Book {
  - previewLink: String
  - title: String
  - authors: String
  + toString(): String
}
class DatabaseHelper {
  - context: Context
  + onCreate(db: SQLiteDatabase)
  + onUpgrade(db: SQLiteDatabase, old: Int, new: Int)
}
Book --> DatabaseHelper : stores >
@enduml
```

### Sequence Diagram (Search & Save Flow)

```plantuml
@startuml
actor User
User -> MainActivity: enterQuery()
MainActivity -> Volley: newRequestQueue()
Volley -> API: GET /volumes?q=query
API --> Volley: JSON response
Volley --> MainActivity: parsed List<Book>
MainActivity -> DBHelper: insert(Book)
@enduml
```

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