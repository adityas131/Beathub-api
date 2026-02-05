# BeatHub Design Document

## 1. Data Relationships

* **Artist**
  Parent entity representing a music creator. An Artist can have multiple Albums and Songs.

* **Album**
  References an Artist. An Album groups multiple Songs and belongs to exactly one Artist.

* **Song**
  References both an Album and an Artist. This avoids duplication and allows flexible querying (e.g., fetch all songs by an artist or all songs in an album).

* **User**
  Independent entity representing an application user. Users can create multiple playlists.

* **Playlist**
  References a User (owner) and contains an array of Song references. A Playlist represents a curated collection of songs created by a user.

---

## 2. Design Decisions (Defend Your Code)

### Q: Why did you reference Songs in the Playlist instead of embedding them?

**A:** Songs are referenced instead of embedded to avoid data duplication and ensure consistency. If a Song’s details change (for example, a title update or duration correction), all playlists referencing that song automatically reflect the update. Embedding songs would require updating every playlist containing that song, which is inefficient and error-prone.

---

### Q: Why does the Song reference both Artist and Album?

**A:** Referencing both allows flexible queries without extra joins. The application can fetch all songs by an artist directly, even across multiple albums, while still supporting album-based views. This design optimizes read performance and simplifies common queries.

---

### Q: Why is the User stored as a reference (`owner`) in Playlist?

**A:** A playlist belongs to exactly one user, and users can have many playlists. Referencing the User avoids duplicating user data across playlists and allows easy population of playlist ownership while keeping user data centralized.

---

### Q: Why use referencing instead of embedding for Artist → Album and Album → Song?

**A:** Referencing keeps the data model scalable. Artists, albums, and songs are reusable entities that may be accessed independently. Embedding would cause large document sizes and make updates harder as the dataset grows.

---

### Q: Why enforce required fields at the schema level?

**A:** Schema-level validation ensures data integrity at the database layer. Critical fields like `owner` in Playlist and `name` in core entities prevent invalid or incomplete documents from being stored, reducing bugs and enforcing consistent data across the application.

---

## 3. Overall Architectural Rationale

The data model favors **normalization with references** over heavy embedding to:

* Reduce duplication
* Maintain consistency across collections
* Support scalability as the application grows
* Enable efficient querying and population using Mongoose

This design closely mirrors real-world music streaming platforms and balances flexibility, performance, and maintainability.
