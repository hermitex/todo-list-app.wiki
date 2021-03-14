# Welcome to the system documentation
## Table of Contents
* Introduction
* Program Specification
* Testing Results
* Bug Fixing
* App Audit
* Competitor App Audit
* Comparisons
* Conclusion


***


_Tiberius, 14 March 2021_

### Introduction
The Todo-list-app is an application that allows the user to list tasks they want to do for ease of management and tracking. The application performs the following functions:
> 1. Adding tasks
> 2. Updating tasks
> 3. Adding tasks
> 4. Toggling task status(Whether done or not)

The app can be viewed here:

And the repository can be found here:
https://github.com/hermitex/todo-list-app

The application embraces the Model, Controller, View (MVC) model in JavaScript. This approach separates data logic(The Model) from the display functionality(The View) and the two are linked together and managed by a separate entity(The Controller).

The Controller performs the following three functions:
1. Listening to user actions from the View
2. Triggering the Model to perform operations due to user interaction
3. Calling the View to update it with the results from the Model operations

## Program Specification

***
A detailed description of the app functionality is found #here.
### HTML File
* Index.html is the entry point to the application. It contains part of the application skeleton.

### CSS Files
* index.css file contains all the CSS styles for the application
* base.css contains the styles that are shared across the application

### JavaScript Files
The JavaScript Files control all the user interactions.

**MVC Model**
* _The app.js_ serves as an instance that initiates the Model, View, and Controller parts of the program
* The _controller.js_ file listens to all user actions and defines the methods that link the Model and the View.
* The _view.js_ file describes the various displaying method








