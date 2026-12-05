# Appendix

This page contains supporting investigation that is useful to the project but is not part of the main implementation line.

## Repository map

```text
src/main/java/com/example/genre_tree/
├── controller/
│   ├── GenreController.java
│   ├── HomeController.java
│   └── SongController.java
├── model/
│   ├── Genre.java
│   ├── GenreTreeNode.java
│   └── Song.java
├── repository/
├── DataLoader.java
└── GenreTreeApplication.java

src/main/resources/
├── templates/
│   └── index.html
└── application.properties
```

## Supporting questions

- Which genre taxonomy is being used, and who defines it?
- How are songs selected as representative examples?
- How should duplicate or overlapping genre labels be handled?
- What happens when a song link is unavailable?
- Which accessibility checks should be applied to the tree interface?

## Reproducibility checklist

- Record the commit or tag.
- Record the Java and Maven versions.
- Record the browser and operating system.
- Record the dataset used.
- Record whether the H2 database was newly initialized.
- Save screenshots or logs for notable results.

