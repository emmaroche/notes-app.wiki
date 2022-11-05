# Test Driven Development

JUnit is an automated testing framework that is designed and written to verify if the added code is working as expected.

JUnit 5 testing was used and written for all the new code that was added to the Controllers > NoteAPI Class, Utils > CategoryUtility class, Utils > ProgressUtility class and Utils > Utilities class in the notes-app.

## **NoteAPI tests:**

<img width="510" alt="Screenshot 2022-11-05 at 12 00 06" src="https://user-images.githubusercontent.com/78028777/200118779-1117c601-ba0a-4cc0-960e-5561c2467598.png">

The NoteAPITest class includes the tests listed above. In each section it tests for empty sets, populated sets and in some cases already exiting sets. 

## **CategoryUtility tests:**

<img width="512" alt="Screenshot 2022-11-05 at 12 04 09" src="https://user-images.githubusercontent.com/78028777/200118966-0fd2450f-b6bf-4ef2-a4b0-c4ef17978a9c.png">

The CategoryUtilityTest class includes the tests listed above. The test checks that you are listing one of the following categories: Home, Work, College, Hobbies, Holiday.

## **ProgressUtility tests:**

<img width="511" alt="Screenshot 2022-11-05 at 12 04 51" src="https://user-images.githubusercontent.com/78028777/200118997-a2ff2700-f1ce-4977-854c-46a8930e52f6.png">

The ProgressUtilityTest class includes the tests listed above. The test checks that you are listing one of the following progresses: To-do, Doing, Done.

## **Utilities tests:**

<img width="512" alt="Screenshot 2022-11-05 at 12 05 06" src="https://user-images.githubusercontent.com/78028777/200119010-17e5e218-e147-4544-8921-d8c102ca79c7.png">

The UtilitiesTest class includes the tests listed above. The test checks that you are adding a valid range e.g The test checks that you are listing one of the following priorities: 1, 2, 3, 4, 5.

The CategoryUtility, ProgressUtility and Utilities tests were written for user validation purposes to ensure users can't enter random data that is not related to the specific field.

_All tests designed and written for the notes-app passed._
