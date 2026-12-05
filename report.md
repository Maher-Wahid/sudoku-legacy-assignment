---
title: "Maintaining a Legacy System"
author: "Maher Wahid"
date: "December 2026"
---

\newpage

# 1. Getting the System Running (Field Notes + Reflection)

## 1.1 The environment I used 

* Java version: 21
* IDE: IntelliJ IDEA
* OS: Windows
* Command Line: Using `WSL` in IntelliJ terminal

## 1.2 The steps I took to get the system running

I found some instructions in the Installation section in the [README.md](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/README.md#installation) on how to run the program.

In the IntelliJ terminal, I did `wsl` and downloaded `mvn` in `wsl` since I didn't have this command. Then according to the instructions, I tried:

```bash
mvn install
```

Unfortunately, it didn't build with the following message:

![Initial Build](./initial-install.png)

There's too many errors going on for me... However, I have highlighted the error that makes the most sense to me. Also, this is a good starting place because using fixing version problems can help resolve other problems as well.

So since it says, `[ERROR]   symbol:   variable VERSION_3_21`, so it seems like there's an issue going with the dependencies. Since I have used maven before, we know information related to these details live in a `pom.xml` file. So I went ahead and checked the version listed in [pom.xml](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/pom.xml) at the root of the project. It turns out there are 3 instances in the dependencies section where we are using `<version>3.19.9</version>`.

Considering the version in the error message and the actual version in the `pom.xml` are different (hence the error), let's update the version so it reflects the right one.

As I was typing, "3.21", I was getting an autofill text saying "3.21.10", so I just went ahead and used this option. I updated the 3 version instances that used the older version to the new "3.21.10". After these changes, I did `mvn  install`:

![Successful Build](success-build.png)

And tada! We have a successful build. Also, by just going up a little bit in the build log, I can see there are tests that are being run and it looks like they all passed:

![Tests in Build](build-tests.png)

Moving on and going back to the [README.md](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/README.md#installation), it says run the following command:

```bash
mvn javafx:run -pl View
```

![Application Loaded](view-working.png)

And we have the application successfully running!

\newpage

# 2. Understanding the System (In Your Own Words)

## 2.1 What the Project Does

The project is really about playing the game Sudoku. The user can play the game in English or Polski. Users have the option to play the game with 3 levels of difficulty: easy, medium, or hard.

From the initial opening screen, the user is able to quit the game, load a game that they have already played, or start a new game.

After deciding if the user wants to play either by starting a new or loading an exist game, they can start playing the actual game Sudoku!

At any point throughout the game, the user is able to save their progress by saving to a file or the database.

![Sudoku Game](game-view.png)

Finally, the project is using a clean interface shown above to hint the user towards what features are available in the game, many of which are discussed above. The user can click these buttons and move around in the game. The user can also look at the terminal output to get updates based on what is happening in the game. For example, the game is being saved or cannot be saved due to files already existing.

## 2.2 Name-in-UI requirement:

To get my name in the application, I am modifying [en_EN.properties](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/resources/sudoku/view/bundles/en_EN.properties#L1).

Here is my name in the main screen!

![Name-in-UI](name-ui-req.png)

\newpage

# 3. Architecture Exploration and Reflection

## 3.1 Describe the architectural style (if any) that appears to be present (e.g., layered, MVC)

![Architectural Style](arch.png)

Based on the above screenshot, it seems like the author is using an MVC architectural style. This is because we can clearly see packages that are labelled model and view as well as classes containing names with 'controller'. 

We can see the responsibilities are likely divided accordingly to how we expect an MVC style to function. For example, we can see that the model package is simply handling classes related to the model:

![Model Package](model.png)

And then we can see in the view package, there are classes that are responsible for organizing and displaying the information in the screen:

![View Package](package-view.png)

However, it is probably a good idea to create a package called controller just so the responsibilities of a view versus the controller can stay. This can help increase maintainability. Overall, the code is still written well because of the separation of packages and this already helps us figure things out easily. Of course, we want always go a step further and makes things even better!

Nonetheless, because of this architectural style, it is easier to make modifications to the existing code to adjust to future needs. For example, adding another screen if we wanted to simply by adding another file to the View Package:

![View Package](view.png)

## 3.2 Separation between UI and Logic

We are able to see a clear separation between UI and Logic. For example for UI, we can see the classes listed in the screenshot below are responsible for displaying and organizing the information on the screen.

![UI](ui.png)

Further, we can see that logic responsibilities have been separated as well in the controller classes listed here:

![Logic/Controller](logic.png)

For example, we can see that [MainMenuController.java](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/MainMenuController.java) is in charge of handling the logic part of the application. The methods within this class such as `handleChangeLanguage`, `loadSavedSudokuGameFromDB`, and `initialize` further support the separation of logic from the rest of the files. We can see that the author really tried to ensure the UI was separated from the logic.

This separation of UI and logic allows us developers to maintain the application more conveniently and efficiently. They are also more readable.

## 3.3 Where is coupling high? Provide at least one specific example (class names + what depends on what)

We have high coupling in [GameController.java](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/GameController.java).

So this controller directly depends on several model classes such as:

* SudokuBoard
  * [Case 1](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/GameController.java#L38)
  * [Case 2](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/GameController.java#L137-L139)
  * [Case 3](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/GameController.java#L65-L66)
* [SudokuField](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/GameController.java#L97)

We can see that the controller directly creates and initializes the Sudoku board, retrieves individual Sudoku fields. It also checks whether the game has ended and uses the Sudoku solver. This means GameController knows quite a lot about how the model works.

This is a big problem because if we change the internal implementation of SudokuBoard or SudokuField, we might also need to modify GameController.

## 3.4 Where is cohesion strong or weak? Provide at least one specific example

There is very strong cohesion in the Dao package.

![DAO](dao.png)

The DAO package demonstrates strong cohesion because its components are focused on a single responsibility and that is providing an abstraction for data access. This makes the code easier to maintain and allows different database implementations to be substituted without changing the DAO package contract.

Particularly, the [FileSudokuBoardDao class](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/Dao/src/main/java/sudoku/dao/models/FileSudokuBoardDao.java) demonstrates strong cohesion because all its methods are closely related to one specific responsibility. It is in charge of managing Sudoku board persistence through file storage. Each method contributes to reading, writing, or managing saved Sudoku boards. This makes the class easier to understand, maintain, and modify because its functionality is focused on one purpose.

\newpage

# 4. Testing and Build State (Automated Test Required)

## 4.1 Tests in the Repository

The repository already has an existing automated test suite using JUnit. Tests are distributed across Model, Dao, and JdbcDao.

There are tests for core Sudoku functionality, including Sudoku board validation, field behaviour, container functionality, and uniqueness checking. The Dao module contains tests for file-based Sudoku board persistence and DAO factory functionality. The JdbcDao module has tests for database persistence operations.

I ran the existing automated tests using `mvn test`. All tests executed successfully, with the following results:

![Tests](test1.png)

![Tests](test2.png)

![Tests](test3.png)

![Tests](test4.png)

This shows that the existing test suite is runnable and all 51 tests passed without failures, errors, or skipped tests.

Overall, the presence of automated tests across all three packages is very good for the project's maintainability. It provides a way to detect errors and verify that important functionality continues to work when changes are made.

## 4.2 Coverage

### 4.2.1 Model

![Coverage 3](./cov3.png)

### 4.2.2 Dao

![Coverage 1](./cov1.png)

### 4.2.3 JdbcDao

![Coverage 2](./cov2.png)

The Model module has the highest coverage at 87%, meaning most of its code is tested. Both Dao and JdbcDao have lower coverage at 41%, meaning there is still quite a bit of code that is not tested. Overall, the project has good testing of its core Sudoku logic, but its data storage code could use more tests.

## 4.3 One Automated Test

I added a JUnit test called `testNamesReturnsSavedBoardNames()` in [FileSudokuBoardDaoTest.java](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/Dao/src/test/java/sudoku/dao/FileSudokuBoardDaoTest.java#L75) to test whether the DAO correctly returns the names of saved Sudoku boards.

This is a unit test because it tests the DAO functionality using local file storage without requiring the full app or an external database.

No refactoring was required because the existing DAO already provided the functionality needed for testing.

Here is the new results from the test run, originally it was 2 tests run, and now we have 3:

![New Test](unit1.png)

![New Test](unit2.png)

\newpage

# 5. Identifying a Maintenance Opportunity (No Implementation Required)

## 5.1 Problem

Currently, when a user starts or loads a Sudoku game and enters the play screen, there is no option to return to the main menu. If the user wants to start another game, load a different saved game, or change the difficulty or language, they must close and restart the application. This creates an inconvenient user experience.

## 5.2 Potential New Feature

Add a "Main Menu" button to the game screen that allows users to return to the main menu without restarting the application.

![New Potential Feature](feature.png)

## 5.3 Affected Classes and Modules

The main changes would be in the View module. The game screen would need a new button, and the [game controller](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/View/src/main/java/sudoku/view/GameController.java) would need functionality to handle returning to the main menu. The existing main menu screen and its controller could be reused. Ideally, the Model and Dao modules would not need to change because this feature mainly concerns screen navigation.

![View Package](button.png)

## 5.4 Architectural Risk

The main risk is incorrect screen navigation or accidentally losing the current game when returning to the menu. Existing navigation could also break if the new functionality is not integrated properly. Tests should verify that returning to the main menu works correctly and that saved game data is not unintentionally lost.

## 5.5 Seam

I would introduce the new functionality through the View layer's navigation logic, specifically in the game controller. A separate navigation method could handle switching back to the main menu. This would keep screen navigation separate from the Sudoku game logic and make future navigation changes easier to maintain.

\newpage

# 6. Overall Maintainability Assessment

## 6.1 Does the system appear actively maintained?

The project does not appear to be actively maintained. The GitHub repository was archived by its owner on April 7, 2026, meaning it is now read-only. This suggests that the original developers are no longer actively maintaining it.

I also had the build issue when first setting up the project. Some dependencies in the root [pom.xml](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/pom.xml) needed updating before the application would compile successfully. Although I was able to fix this and get the application running, it suggests that dependency versions were not kept up to date.

## 6.2 Is technical debt visible?

Yes, there are a few examples of technical debt in the project:

* Outdated dependencies: I had to update dependency versions in the root pom.xml to get the project to build successfully.
* Low test coverage in some modules: Both Dao and JdbcDao have only 41% instruction coverage. This means a significant amount of their code is not being tested.
* Separation of responsibilities: Although the project uses MVC, there is no separate controller package. Controllers are placed directly inside the View package, which could make the project harder to organize as it grows.
* Tight coupling: As discussed earlier, the View module directly depends on JdbcDao, making the presentation layer more dependent on a specific persistence implementation.

Now, while these issues are not necessarily major problems individually, they could make future changes more difficult.

## 6.3 Are SOLID principles respected or violated?

The project follows some SOLID principles reasonably well, but there are also areas that could be improved.

### 6.3.1 Single Responsibility (SRP)

SRP is mostly respected because say for example, [FileSudokuBoardDao.java](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/Dao/src/main/java/sudoku/dao/models/FileSudokuBoardDao.java) focuses on file-based persistence, giving it only one reason to change.

### 6.3.2 Open/Closed (OCP)

OCP is mostly respected because say for example, the [Dao interface](https://github.com/Maher-Wahid/sudoku-legacy-assignment/blob/master/Dao/src/main/java/sudoku/dao/interfaces/Dao.java) allows different persistence implementations, such as file storage and JDBC.

### 6.3.3 Liskov Substitution (LSP)

LSP is unclear because there is not enough evidence to identify a specific violation.

### 6.3.4 Interface Segregation (ISP)

ISP is unclear because the existing DAO interface is relatively simple, and there is no clear evidence of clients being forced to use unnecessary methods.

### 6.3.5 Dependency Inversion (DIP)

DIP is partially violated because the View module directly depends on JdbcDao rather than relying entirely on abstractions.

Overall, the project demonstrates some good object-oriented design practices, particularly through its DAO interfaces and separation of responsibilities. However, there are opportunities to improve how dependencies are managed.

## 6.4 How difficult would it be to extend this system long-term?

I would say that extending this system is moderately easy.

The project already has a good foundation because it uses MVC and separates its functionality into different Maven modules. This makes it easier to understand where new functionality should be added.

For example, adding another persistence implementation could be done by implementing the existing DAO interface. Similarly, adding another screen would mainly involve changes to the View module.

The existing automated tests are also helpful because they allow developers to check whether changes break existing functionality.

However, tight coupling between some modules, limited test coverage in the persistence modules, and the lack of a dedicated controller package could make larger changes more difficult over time.

## 6.5 Would you recommend incremental improvement or a major refactor?

I would recommend incremental improvements rather than a major refactor.

The project already has a reasonable MVC structure, separate Maven modules, and an existing automated test suite. Rewriting the entire application would introduce unnecessary risk when the current architecture is already functional.

Instead, I would focus on smaller improvements, such as:

* Creating a separate Controller package to better organize responsibilities.
* Reducing direct dependencies between View and JdbcDao.
* Increasing test coverage in the Dao and JdbcDao modules.
* Updating dependencies and keeping the build configuration current.
* Adding useful features, such as the ability to return to the main menu without restarting the application.

These improvements could gradually make the application easier to maintain without introducing the risks associated with a complete rewrite.
