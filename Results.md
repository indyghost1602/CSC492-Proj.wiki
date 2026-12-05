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

## Measurements

- Time required to load the initial genre tree: 7.617 seconds
- Time required to load songs data: 11ms

## Results

- Date: 12/4/26
- Result: 7.617 seconds for genre tree application and 11ms for on click data
- Interpretation: Website starts and shows in a reasonable about of time but can possibly increase with more data being added. 
```

