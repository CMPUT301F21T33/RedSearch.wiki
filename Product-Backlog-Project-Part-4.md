We plan to have the app completely running and functioning for project part 4. The final checkpoint consists of a completed application that complies with all of the below user stories.

Update to the product backlog: The final state of certain functionalities has been listed.

# Habits

## **Size: 9 Point This Risk level is determined by the fact there are nine points to complete which is a lot of work, however, the work is minimally difficult and essential for a functioning app**

### US 01.01.01 Risk: Low As a doer, I want to add a habit, giving it a brief title, reason, and date to start, whether it is private or public.

Implemented in the form of a dialog fragment to add the details of the habit An add button within the app to add a new habit -- Completed and functioning

### US 01.02.01 Risk: Low As a doer, I want a habit to have a plan for what days of the week it should regularly occur.

Implemented as a horizontal list of the days of the week buttons to allow the user to select the days of the week The app will keep track of the current time and date, allowing the app to know which day of the week it is, and thus which habits should be performed that day

### US 01.03.01 Risk: Low As a doer, I want to view a given habit and its details.

Implemented as a section of the app (a button that takes you to a new activity) that contains a list of all the habits when the user clicks on a habit they can view and edit the details of the habit in a new activity.

### US 01.04.01 Risk: Low As a doer, I want to edit the details of a habit of mine.

Implemented as an edit button that allows for the specific habit to be edited. If no edit is pushed, the habit is deleted from the database, as the editing functionality expects for the habit to be edited.

### US 01.05.01 Risk: Low As a doer, I want to delete a habit of mine.

Implemented by clicking on a habit, then selecting delete. This includes all of the corresponding habit events. 

### US 01.06.01 Risk: Low As a doer, I want a habit title to be up to 20 characters and a habit reason to be up to 30 characters.

This is implemented through the limitations on the habit class. If an input is larger than the provided parameters, the title is cut off and the substring till the maximum characters is saved.

### US 01.07.01 Risk: Medium As a doer, I want to see what habits I need to do today.

Upon opening the app, the user will see the date of today, and underneath a list of habits that they are to complete today. There is recognition of what the date today and shows the user the list depending on what day of the week it is.

### US 01.08.01 Risk: Low As a doer, I want to see a list of all my habits.

There is another activity where the user is able to view a list of all the habits they have created.

### US 01.08.02 Risk: Low As a doer, I want to manually reorder habits on my list of habits. This will be implemented only in the habit view mode

For now reordering consists of the user having the option to reorder the list alphabetically by selecting the corresponding button. We believed that this reordering allows for a user to better see all of their habits, and having a drag and drop feature for reordering the list would make the list unappealing and more confusing to look through. Hence, a user has the option for a specific type of reordering.

### US 01.09.01 Risk: Medium As a doer, I want for each habit on the list, a visual indicator to show how closely I am following its plan over time.

For each habit on the list, the visual indicator is in the form of a button on the side that changes colour to green, yellow, or red based on the number of times the habit has been completed compared to the number of times that habit should have been. 

## ** Size: 6 Points This risk level was determined by the high number of points and the relative difficulty of the points within, but this functionality is essential for a working app **

### US 02.01.01 Risk: Low As a doer, I want to denote a habit event when I have done a habit as planned.

On opening the app there is a list of habits that must be completed today. Selecting a habit from the list will link to another activity for the user to enter information about the habit event. There is an indicator on whether or not the habit has been completed.

### US 02.02.01 Risk: Low As a doer, I want a habit event to have an optional comment of up to 20 characters.

This limiting of characters can comes from the habit class. If the comment is longer than 20 characters, it is cutoff and only the first 20 characters are saved. 

### US 02.03.01 Risk: Medium As a doer, I want a habit event to have an optional photograph to record what happened.

There is an option for a user to select an image from their phone's photo library or to take a picture from their camera.

### US 02.03.02 Risk Medium: As a doer, I want the photograph for a habit event to be taken with the camera within the app. 

A button in the activity for adding a habit event will allow the user to open their camera to take the picture and save it. If no picture is wanted, the space is left blank.

### US 02.04.01 Risk: Low As a doer, I want to view a given habit event and all its available details.

The user is able to click on a given habit event and see the details for that event.

### US 02.05.01 Risk: Low As a doer, I want to edit the details of a habit event of mine.

The view/edit section is when the user views the details of the habit event they will be able to edit them. There will be labeled sections of the textboxes The information already entered into the habit event will be in place. Currently, the app does not allow for a habit event to be edited as if a habit event has occurred in the past the user should be able to change an event that has already occurred.

### US 02.06.01 Risk: Low As a doer, I want to delete a habit event of mine.

When a habit event is clicked on there will be an option to view/edit the habit and to delete the habit Profile. Currently, the app does not allow for a habit event to be deleted as if a habit event has occurred there should be no reason to delete the past event from records. 

## ** Size: 1 Point, Risk Level: Low This risk is low, as there is only one point and it will be minimal coding to create this **

### US 03.01.01 As a doer, I want to be uniquely identifiable in the system.

The first time the user uses the app, they are prompted to either log in with an existing id or to create a new one, this id is saved in firestore along with the details of their habits and habit events. The user should be able to see which profile they are in and be able to switch accounts. Information is saved between logins.

## ** Habit Following and Sharing Size: 3 Points, This is a high risk, as this code will be more complex to create as well as not necessary to all users for functionality and enjoyment of the app **

### US 04.01.01 Risk: Medium As a doer, I want to ask another doer to follow all their public habits.

There is a social section of the app, where the user is able to ask another user to follow them. There is the ability to search for users which will provide a list of other users.

### US 04.02.01 Risk: High As a doer, I want to grant or deny another doer permission to follow all my public habits.

An ability to be notified that another user has asked to follow you. An ability to allow other users to view your profile. An ability to visit or load another users page

### US 04.03.01 Risk: High As a doer, I want to view the public habits and visual indicators of the other doers I am granted to follow.

A user can view the habits of their friends by entering another activity and viewing their public habits.

## ** Geolocation and Maps Size: 1 Points, Risk Level: Medium **

### US 05.01.01 As a doer, I want a habit event to have an optional location to record where it happened.

There is the property in the add habit event activity to ask a user for a location and to Dave that location in the particular habit event.

### US 06.01.02 Risk Level Medium As a doer, I want the location for a habit event to be specified using a map within the app, with the current phone position as the default location. 

The map functionality shows the users current position. Since emulators are used to run the app, and emulators have no location, the default location is the U of A campus.