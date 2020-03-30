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
**Description**:

Are there enough tests to verify the quality and proper functioning of the application? This includes code coverage.

**Metrics**:
* **Coverage**: Percentage of code that is covered by tests
* **Lines to cover**: Number of lines that could potentially be covered by tests. This excludes blank lines and comment lines.

## Reliability
**Description**: 

This relates to how confident we are that our application will always function properly without encountering anomalies or issues.   

**Metrics**:
* **Bugs**: flaw, mistake or fault in the code that leads to unexpected results during runtime and possibly to a failure.  
* **Effort**: Effort to fix all bug issues. In minutes or in days, assuming an 8h workday.  

## Maintainability
**Description**: 

Maintainability is defined by how flexible an application is in terms extensibility and modification without complete requiring complete restructuring. A sub attribute of maintainability is complexity.  

**Metrics**:
* **Code Smells**: Indication of code that is representative of deeper problems that will require refactoring. 

* **Technical Debt**: Amount of work measured to fixing and improving code after poor design and development choices (code smells). 

* **Debt ratio**: Ratio between the cost to develop the software and the cost to fix it. The Technical Debt Ratio formula given by SonarQube is: Remediation cost / Development cost where the Development cost is the cost to develop a single line of code multiplied by the number of lines of code. 

* **Cyclomatic Complexity**: Metric that computes the independent paths in a software. The higher the measure is, the more complex a software is deemed. It is used to calculate the effort required to test methods. 

* **Cognitive Complexity**: Metric that computes how difficult those same independent paths are to understand, indicating a more precise maintainability metric. 

## Duplications

**Description**:
 
A block of code is considered a duplication when there are at least 10 successive statements across any number of tokens and lines while disregarding indentation and string literals differences. 

**Metrics**:
* **Duplicated lines**: the number of lines that are involved in duplications. 

* **Duplicated blocks**: the number of duplicated blocks of code. 

* **Duplicated files**: The number of files involved in duplications. 

## False Positives

**Description**:
A false positive is a reported issue that does not actually exist in the application and thus does not need to be fixed. SonarQube. Such encountered false positive issues are:
* Some methods not being static
* Package naming conventions
* Number of parents of a class
*Duplicated literals instead of constants