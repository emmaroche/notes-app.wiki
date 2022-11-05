# App Functionality

For Assignment 2, the task was given to add on additional work that was not specified 
in the labs.

**The additional work I added as part of the assignment include:**

* Incorporated two new input fields to the note class (note contents and note progress (To-do, doing, done))

  * The note class now contained noteTitle, noteContents, noteCategory, notePriority, noteProgress, isNoteArchived

* Added new utility classes in the utils folder for validation purposes

* Added functionality to mark a note as completed (this will automatically change the progress to done)

  * The note class now contains noteTitle, noteContents, noteCategory, notePriority, noteProgress, isNoteArchived, isNoteCompleted

* Added additional list methods (list completed notes, list notes in alphabetical order of the titles, list notes by specified priority and list notes by specified progress)

* Added additional count methods (numberOfCompletedNotes, numberOfNotesByProgress)

* Added a search submenu for that includes the searching functionalities

* Improved user interface of the app

* Included Gradle logging

* Added JUnit tests for the applicable functionality above

* Made minor code fixes to NoteAPI.kt and updated the related JUnit tests to accommodate for these fixes

_(The assignment work was put into the Version 4.0 release)_