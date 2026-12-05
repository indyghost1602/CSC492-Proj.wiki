# Results

Results must identify the measurement, the code version that produced it, and the conditions under which it was collected.

## Current implementation evidence

| Measurement or observation | Current result | Version or source | Conditions |
| --- | --- | --- | --- |
| Application framework | Spring Boot 4.2 | [`pom.xml`](https://github.com/indyghost1602/CSC492-Proj/blob/main/pom.xml) | Repository state on the `main` branch. |
| Java version | Java 21 | [`pom.xml`](https://github.com/indyghost1602/CSC492-Proj/blob/main/pom.xml) | Build configuration. |
| Persistence technology | Spring Data JPA with H2 | [`pom.xml`](https://github.com/indyghost1602/CSC492-Proj/blob/main/pom.xml) | H2 is configured as a runtime dependency. |
| Main user-facing template | `index.html` | [`templates/index.html`](https://github.com/indyghost1602/CSC492-Proj/blob/main/src/main/resources/templates/index.html) | Server-rendered web interface. |
| Latest visible commit | `3dfd53e` | [Commit page](https://github.com/indyghost1602/CSC492-Proj/commit/3dfd53e0deddf5694e03e53f915a15bbebfd8c52) | December 3, 2026. |

## Measurements to collect

- Time required to load the initial genre tree.
- Time required to display a selected genre and its songs.
- Number of genres and songs loaded in the test dataset.
- Number of successful and failed navigation or song-selection attempts.
- Usability observations from representative users.
- Browser and machine conditions for every test run.

## Result-entry template

Copy this template for every completed experiment:

```text
### [Measurement name]
- Commit or tag:
- Date:
- Dataset size:
- Environment:
- Procedure:
- Result:
- Interpretation:
```

