# Development Log

This page records what was attempted, what happened, and what was decided. Each entry should be added in reverse chronological order.

## December 3, 2026

- **Repository state:** The latest visible commit is [`3dfd53e`](https://github.com/indyghost1602/CSC492-Proj/commit/3dfd53e0deddf5694e03e53f915a15bbebfd8c52).
- **Change:** Removed YouTube playback controls.
- **Decision:** Keep the user interface focused on genre exploration and song access rather than displaying unnecessary playback controls.
- **Follow-up:** Verify that song links and the remaining interaction flow still work after the control removal.

## Initial project structure

- Created a Spring Boot application named `genre_tree`.
- Selected Java 21 as the project language level.
- Added Spring MVC and Thymeleaf for the web layer.
- Added Spring Data JPA with H2 for persistence and local development.
- Separated the code into controllers, models, repositories, and a data-loading component.

## Future entries

For each future work session, record:

1. The date and commit hash.
2. The feature, experiment, or bug investigated.
3. The observed result.
4. The decision made and the reason for it.
5. Any follow-up test or unresolved issue.

