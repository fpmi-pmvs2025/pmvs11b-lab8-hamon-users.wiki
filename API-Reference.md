This section documents the **Google Books API** calls used by the app. ([Google for Developers][7])

| Method | Endpoint                                                 | Description                             |
| ------ | -------------------------------------------------------- | --------------------------------------- |
| GET    | `https://www.googleapis.com/books/v1/volumes?q={query}`  | Searches for volumes matching `query`.  |
| GET    | `https://www.googleapis.com/books/v1/volumes/{volumeId}` | Retrieves detailed metadata for a book. |

#### Request Parameters

* `q` (required): Full-text search terms.
* `maxResults` (optional): Number of results (default 10, max 40).
* `orderBy` (optional): `relevance` or `newest`.

#### Response Schema (Volume Item)

```json
{
  "kind": "books#volume",
  "id": "xyz123",
  "volumeInfo": {
    "title": "Example Book",
    "authors": ["Author A", "Author B"],
    "publisher": "Publisher Name",
    "publishedDate": "2023-01-01",
    "description": "…",
    "pageCount": 350,
    "imageLinks": { "thumbnail": "…" },
    "previewLink": "…",
    "infoLink": "…",
    "saleInfo": { "buyLink": "…" }
  }
}
```

---
