# Development Log

This page records what was attempted, what happened, and what was decided.

## December 5, 2026

- **Repository state:** The latest visible commit is [d77100f]
- **Change:** Added the LaTeX project report
- **Decision:** Added a LaTeX report to the repository
- **Follow-up:** none

## December 4, 2026

- **Repository state:** The latest visible commit is [8e8e5fa]
- **Change:** Show top songs for selected genres and fix application
- **Decision:** There were a lot of problems with the application and it would not run, this build now runs the application and displays the correct information.
- **Follow-up:** Final push

## December 3, 2026

- **Repository state:** The latest visible commit is 3dfd53e
- **Change:** Removed YouTube playback controls.
- **Decision:** Keep the user interface focused on genre exploration and song access rather than displaying unnecessary playback controls. Also not able to add YouTube integration without paying for use and copyrighting issues.
- **Follow-up:** Verify that the application works

## December 3, 2026

- **Repository state:** The latest visible commit is 2401d12
- **Change:** Expanded child genre and song seed data
- **Decision:** Added genre trees and song data within the genres so that nodes have data that is able to be seen.
- **Follow-up:** Verify that the YouTube playback is working and are able to use it. 

## December 3, 2026

- **Repository state: **The latest visible commit is [215d203]
- **Change:** Added hierarchical genre tree support
- **Decision:** Added support to be able to have genres with parents and children to show how these genres are related to each other. 
- **Follow-up:** Add more child genres and song data so use has data to view and interact with.

## December 3, 2026

- **Repository state: **The latest visible commit is [c08a9b4]
- **Change:** Added YouTube playback controls
- **Decision:** Tried to implement YouTube playback and integrate controls for the YouTube play back 
- **Follow-up:** Be able to add genres that are children of main genres to show how genres are subgenres of a main genre


## December 3, 2026

- **Repository state: ** The latest visible commit is [91b4933]
- **Change: ** Improve genre tree browsing and song filters
- **Decision: ** Allow users to filter through the genres and songs
- **Follow-up: ** Try to add YouTube playback integration

## December 3, 2026

- **Repository state: ** The latest visible commit is [527f3a4]
- **Change: ** Add hover styling to genre nodes
- **Decision: ** When the cursor hovers over the genre nodes it highlights them
- **Follow-up: ** Improve searching through genre tree and add song filters

## December 3, 2026

- **Repository state: ** The latest visible commit is [c191359]
- **Change: ** Refine genre details and song lists
- **Decision: ** Adjusted the genre details for better details on what they are and added song lists with song name, artist, year, and ranking
- **Follow-up: ** Add hovering with the cursor to make it clear when you click on a genre node

## December 3, 2026

- **Repository state: ** The latest visible commit is [8e696bc]
- **Change: ** Improve interactive genre tree display
- **Decision: ** 
- **Follow-up: ** Make adjustments to the genre details and genre tree


## December 2, 2026

- **Repository state: ** The latest visible commit is [fb9f975]
- **Change: ** Improved interactive genre tree navigation
- **Decision: ** 
- **Follow-up: ** Improve the genre tree display


## December 1, 2026
- **Repository state: ** The latest visible commit is [7b83ef0]
- **Change: ** Build interactive genre tree page
- **Decision: ** Built the tree page for users to be able to interact and use
- **Follow-up: ** Continue work on genre tree 

## December 1, 2026

- **Repository state: **The latest visible commit is [7f2f5af]
- **Change: ** Add genre and song API endpoints
- **Decision: ** 
- **Follow-up: ** Build the interactive genre tree page


## December 1, 2026

- **Repository state: **The latest visible commit is [4966889]
- **Change: ** Add songs to genre tree
- **Decision: ** Manually added data to genre trees that can be displayed when interacted with
- **Follow-up: ** Add genre and song endpoints


## November 30, 2026

- **Repository state: ** The latest visible commit is [cdda1cc]
- **Change: ** Persist genre data with H2
- **Decision: **
- **Follow-up: ** Add data to the genre trees that can be displayed


## November 30, 2026

- **Repository state:  **The latest visible commit is [e8099d7]
- **Change: ** Add genre tree Spring Boot Project
- **Decision: ** Add Spring Boot for the project
- **Follow-up: ** Start genre data


## Initial project structure

- Created a Spring Boot application named `genre_tree`.
- Selected Java 21 as the project language level.
- Added Spring MVC and Thymeleaf for the web layer.
- Added Spring Data JPA with H2 for persistence and local development.
- Separated the code into controllers, models, repositories, and a data-loading component.


