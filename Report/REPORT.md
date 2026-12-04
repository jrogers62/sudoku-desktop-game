# Legacy Maintenance Report

## 1) Getting the System to Run

### Environment Used
- IDE: Android Studio
- Java version: 25.0.3
- OS: Windows 11

### Steps Taken to Run
- Installed Apache Maven 3.10.2
- Ran `mvn install`
- Updated the jooq version to 3.21.10 in `pom.xml`
- used the `mvn javafx:run -pl View` command to run the program

### Issues Encountered, Diagnoses, and Solutions
- When installing Maven, the mvn commands were not recognized. Turns out my command line didn't recognize `mvn`.
  I had to manually add the Maven bin directory to the PATH environment variable.
- When I ran mvn install, many errors were coming from the jooq library. I realized that there was probably
  an issue with the version of jooq, so I updated the version of jooq, and it fixed it.

### Overall Strategy
My strategy was to look through the README.md, follow the instructions, and as I did, I read the output errors.
From the stack traces of the errors, I found out that many of the issues lay in the pom.xml file dependencies and in the PATH environment variable.
Then, I looked into the pom.xml and the PATH variable to make necessary changes.

**EVIDENCE:**

![BuildSuccessEvidence.png](BuildSuccessEvidence.png)
![AppRunningEvidence.png](AppRunningEvidence.png)

## 2) Understanding of the System

### Problems solved
- This project creates a 9x9-sized board with pre-placed numbers where no row, column, or square section has
  more than one of each number from 1-9. Additionally, it validates when the user has successfully entered a valid
  solution.

### Major Features
- pre-number population (based on difficulty)
- solution verification
- save and load game state to the database or your local files

### How is it Interacted With
- The user interacts with it by typing numbers into the squares. Once all the squares are filled, the program tells the user if it's valid. The user can also save their work
  to the database or their computer with the press of a button. Additionally, there is a menu screen where the user can choose a difficulty.

  **Evidence:**
  ![img.png](ChangedUILabelEvidence.png)

## 3) Architecture Exploration/Reflection

### Architectural Style
- The project seems to follow the MVC style with View and Controller elements in the `View` folder and Model
  elements in the `Model` folder

### Division of Responsibilities
- The `View/src/main/resoureces` folder is responsible for all the UI components
- The `View/src/main/java/sudoku/view` folder holds the controllers that connect UI to the Control layer
- The `Model/src/main/sudoku/model` folder holds all the business logic and domain objects like `SudokuBoard.`
  which is what the model layer is meant to do.

### Separation of UI and Logic
- Yes, most of the business logic happens in the Model folder mentioned above. Like the `UniqueChecker`
  that checks if all the SudokuFields are valid. While in the View folder mentioned above, there are mainly just UI
  elements and controllers, like `MainMenu.fxml` and `MainMenuController.java`

### Instances of High Coupling
- The `UniqueChecker` class relies on the specific implementation of the `SudokuField` class

### Instances of Low and High Cohesion
- The `UniqueChecker` is also an example of high cohesion, since its only responsibility is to verify the Sudoku board
- The `SudokuBaseContainer` class could be classified as having low cohesion, since it is responsible for
  verifying a field, converting it to a string, and hashing. These could all be implemented as multiple classes.

### Reflection on Architecture Maintainability
- The project is relatively maintainable but with some issues. For example, we are not implementing
  `SudokuRows`, `SudokuColumns`, and `SudokuFields` as interfaces, making it difficult to replace them with stubs or alternate implementations. Additionally, classes like
  `SudokuBaseClass` do too much with functions like `equals()`, `hashCode()`, `toString()`, and `verify()`. These could be split into multiple classes with interfaces to allow
  for test doubles or alternate implementations of specific functionalities.


## 4) Testing and Build State

### Are there tests?
- Yes, there are many tests throughout the project. There are tests in the `dbdcDao`, `Dao`, and `Model` layers.

### Are the tests runnable?
- Yes, you can run them with
```bash
mvn test
```
They live in the `src/test` folders in the `dbdcDao`, `Dao`, and `Model` directories.
The tests cover business logic, database creation, and file system management.

### Test Added
- I tested the `UniqueChecker` to see if it could handle the case where all fields are the same
- This is a unit test because it only tests the `checkUnique()` method. I chose a unit test because I only needed to test `UniqueChecker` to verify that the `checkUnique()` method
  worked with all values the same.
- I tested this because there was another test somewhere else that used `UniqueChecker` with all values of 1.
- No refactoring needed; it was just run with the other tests alongside.
- The test lives in `Model/src/test/java/helpers/UniqueCheckerTest.java`

**Evidence:**
![img.png](TestPassedEvidence.png)


# 5) Identifying a Maintenance Opportunity

### Problem
- The `uniqueChecker` cannot be swapped out for a double or alternative implementation via dependency injection
- I would add a `uniqueChecker` interface and have the original `uniqueChecker` now called `uniqueCheckerReal`
  Implement `uniqueChecker`. Then I would make sure that uniqueChecker is injected.

### Modules/Classes Affected
- This change would affect the `UniqueChecker.java` class in the `Model` module and also the associated
  `UniqueCheckerTest.java` would also have to be changed accordingly.

### Potential Risk
- There would not be much risk with this change since `UniqueChecker` only has one method that is called
  in only 2 different files. It could easily be replaced with a generic interface. However, forgetting to change one of those methods to include dependency injection
  Could cause unexpected behaviour. Like if the methods that use `checkUnique()` don't have an injection, then they might call `UniqueCheckerReal` directly if the IDE refactored it automatically.

### Where to put the seam
- I would have to inject `UniqueChecker` in the `verify()` method inside the `SudokuBaseContainer` class.
- Additionally, I would also have to make an injection in the `UniqueCheckerTest` for all 4 tests in that file


# 6) Maintainability Assessment

### Does the System seem to be Actively Maintained?
- No, because many of the dependencies are outdated, such as `jooq` and `maven`. Additionally, during the process of getting the program to run, I discovered that many of the
  other dependencies like `openFX` and `maven.apache` were also using older versions, which I decided to update.

### Visible tech-debt
- The lack of dependency injection is, in my opinion, a considerable source of tech debt. For example,
  `SudokuRow`, `SudokuColumn`, and `Sudokubox` are all implemented without an interface. This makes it difficult for
  future modifications because you can't pass in a test double or make an alternative implementation. Also, having
  non-interface-based classes increases coupling since classes that use them, like `SudokuBoard`, have to make concrete
  instantiations using `new` instead of injecting them.
- Interfaces such as 'Cloneable` should include a `clone()` method to avoid unknowing developers from cloning objects that
  can't be cloned.
- Critical algorithm logic such as board validation in `UniqueChecker` contains no
  inline comments or architectural diagrams, increasing cognitive load for onboarding developers

### SOLID Violations
- Single responsibility principle is violated in classes like `SudokuBaseClass` because it is trying to do too much
  like `verify()`, `toString()`, `toHash()`.
- Open Closed Principle is violated in classes like `SudokuBoard` because if you wanted to add
  16x16 grid support, for example, you would have to directly modify the `SudokuBoard` functions.
  This is because `SudokuBoard` has hard-coded board size variables.

### Extension Difficulty
- Extension of this project would be difficult due to lack of dependency injection and how the code is overall
  designed to work with specifically a 9x9 grid. As mentioned previously, if you wanted to make a 16x16 grid
  or if you wanted to consider diagonal rows, you would have to go into the code and modify it. This makes it
  difficult for unfamiliar developers to add new features to the project.

### Suggested Refactor Strategy
- I would suggest an iterative approach. Although there are many issues with how the code is written. A great deal of
  the existing logic and structure is robust and could be changed into a solid foundation.