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
 1. Adding tasks
 2. Updating tasks
 3. Adding tasks
 4. Toggling task status(Whether done or not)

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

**Other Files**
* _helper.js_ contains helper functions to manipulate the DOM elements
* _store.js_ contains sample data storage.
* _template.js_ contains template functions to display the list of to-do items, change the state of buttons and escape characters.



Testing results
Two stages of testing were performed: manual testing and automatic Jasmine based testing

During manual testing two bugs were found:

misspelling function declaration "addItem"
risky random ID generating for list elements without checking its past occurrence
Process of automatic Jasmine testing required writing additional test to already written ones. Basing on existing testing strategy new tests where added. Newly created tests were supposed to check following cases:

should show entries on start-up
should show active entries
should show completed entries
should show the content block when todos exists
should highlight "All" filter by default
should toggle all todos to completed
should update the view
should add a new todo to the model
should remove an entry from the model
During test writing for styling of checkbox state another bug was found . There was impropriate ID declaration in <label> selector preventing proper element styling

Bug fixing
The following list presents bugs and the way they were corrected:

in controller.js
found

  `Controller.prototype.adddItem`
replaced with

  `Controller.prototype.addItem`
in index.html
found

`  <input class="toggle-all" type="checkbox">`
`replaced with`

  `<input class="toggle-all" id="toggle-all" type="checkbox">`
`in store.js`

found

`  for (var i = 0; i < 6; i++) {`
    `newId += charset.charAt(Math.floor(Math.random() * charset.length));`
  `}`
replaced with

`  var isUnique = false;`

  `while (!isUnique){`
    `for (var i = 0; i < 6; i++) {`
      `newId += charset.charAt(Math.floor(Math.random() * charset.length));`
    `}`
    `isUnique = true;`
    `for (var i = 0; i < todos.length; i++) {`
      `if (todos[i].id == newId) {`
        `isUnique = false;`
      `}`
    `}`
  `}`
Audit
Basing on audit analysis it can be stated that page loads fast, uses small amount of memory and displays content immediately. It is based only on html, css and vanilla javascript sources and doesn't require any media files, like images or video as well as fonts or heavy and complicated style files.

Audit was performed using Developer Tools in Chrome browser (v.64, 64-bit) on Windows 10 machine. Tested page was hosted on github pages at this following link kristoferek.github.io/todo-list-app/.

Loading
(The worst achieved result)

Transferred: 27.7 KB
Transfer time: 625ms
DOM loads: 507ms
Page loads in: 652ms
JS memory heap: 9.2 - 17.2MB
The majority of loading time is done by JS scripting - over 50%, while rendering and painting take less then 10%.

Memory required by application to start is lower then 20MB which is more then suitable for majority of devices (even older ones).

Loading testing results are available on below:


