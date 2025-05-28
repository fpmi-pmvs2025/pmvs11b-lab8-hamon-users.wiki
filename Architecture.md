The app follows a three-layer architecture:

1. **UI Layer**: Android Activities and RecyclerView adapters handle user interactions.
2. **Network Layer**: Uses Volley 1.2.1 to perform HTTP JSON requests to `https://www.googleapis.com/books/v1/volumes`. ([Google GitHub][5])
3. **Persistence Layer**: A subclass of `SQLiteOpenHelper` manages a local SQLite database to store favorite books. ([Android Developers][6])

A typical **search‐and‐save** sequence is:

* User enters a query → Volley queues an HTTP request → JSON is parsed into `Book` model objects → results displayed in RecyclerView → user taps “Save” → `Book` is inserted into SQLite.

---
