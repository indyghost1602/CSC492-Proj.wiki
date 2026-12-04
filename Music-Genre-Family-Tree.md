# Music Genre Family Tree Wiki

## Project overview

The Music Genre Family Tree is a Spring Boot web application that organizes music genres into a parent-child hierarchy. Users can explore how genres are related, select a genre, view its description, and see its top songs.

The application currently supports:

- A D3.js family-tree visualization
- Parent-child genre relationships
- Connecting lines between related genres
- Genre descriptions and origin years
- Top songs for each genre
- Song ranking, artist, and release year information
- Search by song title or artist
- Ranking filters
- An H2 database for local development

YouTube playback has intentionally been removed from the current version.

## Technology stack

### Backend

- Java 21
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- H2 Database
- Maven

### Frontend

- HTML
- CSS
- JavaScript
- D3.js version 7
- Thymeleaf page templates

## Application architecture

```mermaid
flowchart TD
    Browser[Browser] --> Page[index.html]
    Page --> D3[D3.js tree]
    Page --> GenreAPI[Genre REST API]
    Page --> SongAPI[Song REST API]
    GenreAPI --> GenreRepository[Genre repository]
    SongAPI --> SongRepository[Song repository]
    GenreRepository --> Database[(H2 database)]
    SongRepository --> Database
```

## Project structure

```text
src/
├── main/
│   ├── java/com/example/genre_tree/
│   │   ├── controller/
│   │   │   ├── GenreController.java
│   │   │   ├── HomeController.java
│   │   │   └── SongController.java
│   │   ├── model/
│   │   │   ├── Genre.java
│   │   │   ├── GenreTreeNode.java
│   │   │   └── Song.java
│   │   ├── repository/
│   │   │   ├── GenreRepository.java
│   │   │   └── SongRepository.java
│   │   ├── DataLoader.java
│   │   └── GenreTreeApplication.java
│   └── resources/
│       ├── templates/index.html
│       └── application.properties
└── test/
```

## Running the project

### Requirements

- Java 21 or later
- Internet access the first time Maven downloads dependencies
- Visual Studio Code or another Java IDE

### Start the application on Windows

Open a terminal in the project directory and run:

```powershell
.\mvnw.cmd spring-boot:run
```

Open the website at:

```text
http://localhost:8080/
```

### Start the application on macOS or Linux

```bash
./mvnw spring-boot:run
```

## Database configuration

The project uses a file-based H2 database configured in `application.properties`:

```properties
spring.datasource.url=jdbc:h2:file:./data/musictree
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

The database is created in:

```text
data/musictree.mv.db
```

The application seeds genres and songs through `DataLoader.java` when the database is empty.

To reload the seed data after changing `DataLoader.java`:

1. Stop the application.
2. Delete `data/musictree.mv.db`.
3. Restart Spring Boot.

The loader contains this protection against duplicate records:

```java
if (genreRepository.count() > 0) {
    return;
}
```

## Genre data model

Each genre contains:

| Field | Description |
|---|---|
| `id` | Unique database identifier |
| `name` | Genre name |
| `description` | Description of the genre |
| `originYear` | Approximate beginning of the genre |
| `parent` | Parent genre in the tree |
| `children` | Child genres below it |

The parent-child relationship is implemented in `Genre.java`:

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "parent_id")
private Genre parent;
```

This allows the database to represent relationships such as:

```text
Music
└── Blues
    └── Rock
        ├── Alternative Rock
        ├── Heavy Metal
        └── Punk Rock
```

The nested response is created by `GenreTreeNode.java`. The tree endpoint returns the nested structure needed by D3.js.

## Song data model

Each song contains:

| Field | Description |
|---|---|
| `id` | Unique database identifier |
| `title` | Song title |
| `artist` | Performing artist or group |
| `ranking` | Position in the genre list |
| `releaseYear` | Year the song was released |
| `genre` | Genre associated with the song |

Songs are related to genres using:

```java
@ManyToOne
@JoinColumn(name = "genre_id")
private Genre genre;
```

## REST API

### Genre endpoints

#### Get all genres

```http
GET /api/genres
```

Returns a flat list used to populate the genre filter.

#### Get the complete genre tree

```http
GET /api/genres/tree
```

Returns nested parent-child genre data for D3.js.

Example:

```json
{
  "id": 1,
  "name": "Music",
  "description": "The collection of organized sound and musical traditions.",
  "originYear": 1000,
  "children": [
    {
      "id": 2,
      "name": "Blues",
      "children": []
    }
  ]
}
```

#### Get one genre

```http
GET /api/genres/{id}
```

#### Create a genre

```http
POST /api/genres
```

#### Update a genre

```http
PUT /api/genres/{id}
```

#### Delete a genre

```http
DELETE /api/genres/{id}
```

### Song endpoints

#### Get songs for a genre

```http
GET /api/genres/{genreId}/songs
```

Songs are returned in ascending ranking order.

#### Get all songs

```http
GET /api/songs
```

#### Get one song

```http
GET /api/songs/{id}
```

#### Add a song

```http
POST /api/songs
```

#### Delete a song

```http
DELETE /api/songs/{id}
```

## How the frontend works

When the page loads:

1. JavaScript requests `/api/genres/tree`.
2. JavaScript requests `/api/genres` for the dropdown filter.
3. D3.js converts the nested response into a hierarchy.
4. D3.js creates circles for genres.
5. D3.js creates lines for parent-child relationships.

When a user selects a genre:

1. The selected node is highlighted.
2. The genre description is displayed.
3. The origin year is displayed.
4. `/api/genres/{genreId}/songs` is requested.
5. The top 10 songs are displayed in the table.

The song table supports:

- Searching by title
- Searching by artist
- Filtering by ranking range

## Troubleshooting

### The tree is empty

Check that this endpoint returns nested JSON:

```text
http://localhost:8080/api/genres/tree
```

If the endpoint reports that the Music root was not found, reload the database seed data.

### New genres do not appear

Delete:

```text
data/musictree.mv.db
```

Then restart the application.

### Songs do not appear

Check that the selected genre has songs associated with its database ID. Test the endpoint directly:

```text
http://localhost:8080/api/genres/1/songs
```

### Maven cannot start

Verify Java:

```bash
java --version
```

Then try:

```bash
./mvnw clean test
```

On Windows, use:

```powershell
.\mvnw.cmd clean test
```

## Future improvements

- Add multiple parent relationships using a graph model
- Add more genres with more songs that can further branch out and connect the tree
- Add a "favorite" feature to allow users to save their favorite genres and add it to a separate list for easy access
- Add an administrator page for editing genres and songs
- Replace H2 with PostgreSQL or MySQL for deployment
- Add YouTube or Spotify integration to allow playback within the browser
