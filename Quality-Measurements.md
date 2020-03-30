In order to ensure the long-term prosperity and minimize the technical debt of our project, it is crucial that some quality measurements must be followed throughout development. Such measurements include project size, testability, reliability, maintainability, and code duplication. Each quality is measured based on a few of metrics which are mostly retrieved with the help of SonarQube. Here is the list of qualities and metrics used to assess our project:

## Rate of delivery 
**Description:**

Amount of work completed in relation to the time frame. In the case of software, this is tied to velocity.

**Metrics:**
* Refer to the burndown chart for the proportion of story points and issues that are completed on time for each sprint

## Size
**Description:**

The size metrics gives an idea of the overall size of the project in respect to quantity of code and code structure elements. In Sprint 3, many features were implemented explaining the notable increase in the size metrics below. Furthermore, a significant amount of refactoring was done in efforts to achieve high cohesion and low coupling in two major classes. This contributes to explaining the important increase in the number of classes added during this sprint.

**Metrics:**
* **Lines**: Number of physical lines (number of carriages returns). 
* **Lines of code**: Number of physical lines that contain at least one logical character. 

## Testability
**Description**

Are there enough tests to verify the quality and proper functioning of the application? This includes code coverage.

**Metrics**
* **Coverage**: Percentage of code that is covered by tests
* **Lines to cover**: Number of lines that could potentially be covered by tests. This excludes blank lines and comment lines.