# Design

## Design goal

The system is designed to make relationships between music genres easy to inspect while also giving users a direct path from a genre to representative songs.

## Architecture

The project follows a conventional Spring MVC structure:

1. A browser requests a page or genre/song action.
2. A controller receives the request and coordinates the response.
3. Domain classes represent genres, tree nodes, and songs.
4. Repository classes provide persistence through Spring Data JPA.
5. Thymeleaf renders the response in `index.html`.
6. H2 supplies a lightweight database for development and testing.

This separation keeps presentation, request handling, domain logic, and persistence from being tightly coupled.

## Data model

- **Genre:** stores the information needed to describe a music genre.
- **GenreTreeNode:** represents a genre in the hierarchy and supports parent/child relationships.
- **Song:** stores the representative song information associated with a genre.
- **DataLoader:** initializes the application with the project’s starting genre and song data.

## Why a tree

A tree matches the project’s main idea: genres can be grouped into broader categories while retaining meaningful parent-child relationships. It also gives the interface a visual structure that is easier to navigate than a single flat list when users are comparing related genres.

## Rejected or deferred approaches

- **Flat genre list:** easier to implement, but it does not communicate relationships between genres.
- **A fully external music-service backend:** could provide more data, but it would introduce authentication, rate limits, network failures, and dependency on a third-party service.
- **A large client-side JavaScript framework:** would add complexity that is not required for the current server-rendered prototype.
- **A production database as the initial dependency:** unnecessary for local development; H2 keeps setup simple while the data model is being evaluated.

## Design questions to resolve

- Should the tree support arbitrary depth or a fixed number of levels?
- Should songs be embedded in the genre response or loaded only after a user selects a genre?
- What interaction best communicates that two genres are related?
- Which usability and performance measurements should define success?

