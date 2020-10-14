_This page is still in progress.._

# Development process and conventions (Level 3)

Create an issue or find an existing one. Assign to yourself. Create a branch to work on issue (include useful  git commands with examples here, how to merge master if master moves on before pull request). Commit frequently, informative commit messages. Document thinking process and decisions in the comments of the issue. Ask questions by tagging people in the issues if needed. Things to test before you are done. Make pull request (reference issue in the request) and ask someone to review.

### Project Structure
Inside this repository there are five folders. Databasejs holds the code for connecting to the Firebase Realtime Database from any part of the system. Robotapijs contains all of the robot functions that are used in robot programming or the frontend/backend. The robotfrontend/robotbackend/robotprogramming are the main screens on the emarsoftware website.
Generally, the system works by writing to the database from one device/part of the system and listening/reading to the database from another device/part of the system.

More detailed description of the software architecture here.
The Firebase database data model.
How actions, states, inputs etc work (e.g. back end needs to overwrite 'say' action command so it says it only once).

What different things are called.

Code style. How to document code (comments, function doc). camelCase in JS, dashes in CSS, folder structure, file naming conventions. 

[<< Go back to the list of tutorials](https://github.com/mayacakmak/emarsoftware/wiki#tutorials)