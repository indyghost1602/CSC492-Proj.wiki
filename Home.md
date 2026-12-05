# Music Genre Trees

## Research question

How can a web-based music genre tree help users explore relationships among music genres and discover representative songs?

## Project overview

This project is a Spring Boot web application that displays music genres as a tree, shows relationships between genres, and allows users to play or explore representative songs from each genre. The current repository uses Java 21, Spring Boot 4.2, Spring MVC, Thymeleaf, Spring Data JPA, and an H2 database.

## Wiki pages

- [Log](Log) — dated development entries, experiments, decisions, and problems encountered.
- [Design](Design) — the application architecture, data model, interface decisions, and rejected approaches.
- [Results](Results) — measurements, test outcomes, screenshots, and the commit or tag that produced each result.
- [Reading](Reading) — papers, documentation, and other sources that inform the research question.
- [Appendix](Appendix) — supporting investigation that is useful but outside the main project line.

## Current implementation

The application is organized into the following major areas:

| Area | Repository location | Responsibility |
| --- | --- | --- |
| Application entry point and data loading | `src/main/java/com/example/genre_tree/` | Starts the application and loads project data. |
| Controllers | `controller/` | Handles home, genre, and song requests. |
| Domain model | `model/` | Represents `Genre`, `GenreTreeNode`, and `Song`. |
| Persistence | `repository/` | Provides data-access components through JPA. |
| User interface | `src/main/resources/templates/index.html` | Presents the music genre tree and interaction controls. |

## Project status

The repository currently contains the core Spring Boot structure, genre-tree model, controllers, persistence layer, data loader, and a browser interface. Performance measurements, usability observations, and a finalized evaluation plan should be added to the [Results](Results) page as the project is tested.

