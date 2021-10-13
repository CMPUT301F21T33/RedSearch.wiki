### Habits
Size: 9 Points, Risk Level: Medium
This Risk level is determined by the fact there are nine points to complete which is a lot of work, however, the work is minimally difficult and essential for a functioning app

US 01.01.01
As a doer, I want to add a habit, giving it a brief title, reason, and date to start.
* Implemented in the form of a dialog fragment to add the details of the habit
* An add button within the app to add a new habit

US 01.02.01
As a doer, I want a habit to have a plan for what days of the week it should regularly occur.
* Implemented as a list of the days of the week with checkmarks underneath them to allow the user to select the days of the week 
* The app will keep track of the current time and date, allowing the app to know which day of the week it is, and thus which habits should be performed that day

US 01.03.01
As a doer, I want to view a given habit and its details.
* There will be a section of the app (a button that takes you to a new activity, or a side bar)that contains a list of all the habits when the user clicks on a habit they can view and edit the details of the habit in a dialog fragment 

US 01.04.01
As a doer, I want to edit the details of a habit of mine.
* There will be a section of the app (a button that takes you to a new activity, or a sidebar)that contains a list of all the habits when the user clicks on a habit they can view and edit the details of the habit in a dialog fragment 

US 01.05.01
As a doer, I want to delete a habit of mine.
* When clicking on a habit the user will be prompted to either selected to edit/view the habit or to delete the habit

US 01.06.01
As a doer, I want a habit title to be up to 20 characters and a habit reason to be up to 30 characters.
* This can be implemented through the limitations on the textEdits within the dialog fragment where the habits are created and edited

US 01.07.01
As a doer, I want to see what habits I need to do today.
* Upon opening the app, the user will see the date of today, and underneath a list of habits that they are to complete today

US 01.08.01
As a doer, I want to see a list of all my habits.
* There will be another activity where the user is able to view a list of all the habits they have created

US 01.09.01
As a doer, I want for each habit on the list, a visual indicator to show how closely I am following its plan over time.
* For each habit on the list, the visual indicator will be in the form of a button on the side that changes colour from green to red over a spectrum based on the number of times the habit has been completed over the number of times that habit should have been performed mapped to an RGB value

### Habit Events
Size: 6 Points, Risk Level: Medium
This risk level was determined by the high number of points and the relative difficulty of the points within, but this functionality is essential for a working app

US 02.01.01
As a doer, I want to denote a habit event when I have done a habit as planned.
* On opening the app there will be a list of habits that must be completed today with a button the press that says completed that will link to a dialog fragment to enter information about the habit event

US 02.02.01
As a doer, I want a habit event to have an optional comment of up to 20 characters.
* This limiting of characters can come from the Textedit that is used for input

US 02.03.01
As a doer, I want a habit event to have an optional photograph to record what happened.
* There will be a section of the habit event details that allows the user to put a photo in of the habit, otherwise that space is left blank

US 02.04.01
As a doer, I want to view a given habit event and all its available details.
* The user will be able to click on a given habit event and see the details for that event

US 02.05.01
As a doer, I want to edit the details of a habit event of mine.
* The view/edit section will be similar as when the user is viewing the details they will be able to edit them

US 02.06.01
As a doer, I want to delete a habit event of mine.
* When a habit event is clicked on there will be an option to view/edit the habit and to delete the habit

### Profile
Size: 1 Point, Risk Level: Low
This risk is low, as there is only one point and it will be minimal coding to create this

US 03.01.01
As a doer, I want to be uniquely identifiable in the system.
* The first time the user uses the app, they will be prompted to either log in with an existing id or to create a new one, this id will be saved in firestore along with the details of their habits and habit events

### Habit Following and Sharing
Size: 3 Points, Risk Level: High
This is a high risk, as this code will be more complex to create as well as not necessary to all users for functionality and enjoyment of the app

US 04.01.01
As a doer, I want to ask another doer to follow all their habits.
* There will be a social section of the app, where 

US 04.02.01
As a doer, I want to grant or deny another doer permission to follow all my habits.

US 04.03.01
As a doer, I want to view the habits and visual indicators of the other doers I am granted to follow.

### Geolocation and Maps
Size: 1 Points, Risk Level: Medium

US 05.01.01
As a doer, I want to a habit event to have an optional location to record where it happened.