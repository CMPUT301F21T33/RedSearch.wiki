# Feedback Given

CodeBase: Missing useful comments in the code. Code is readable. I was able to sign in without a password and username, no signup page. I can not create new habits or events to see the connectivity to the server. Also unable to delete or edit default habits. Less than half requirements are partially done, with poor or no connectivity to the server.

_We have worked to add more documentation to the entire codebase. We have also been consistently working to add more functionality. In project part 3 we had the separate pieces of the app functioning, now we have connected the disjoint classes to work together as a functional app._

Code Documentation: Write more comprehensive and detailed Javadoc comments. Explain the use/functionality of a function/variable.

_We have added more Javadoc comments to the files within the code to better describe the use and functionality of components._

Product Backlog: Good job, nice details in your story descriptions

_Great work team! Ensure we keep this up for the final project part_

Test Case: Good unit tests, comprehensive testing suite. Should have some UI tests as well, however. Similar to the intent testings lab, simulate buttons presses, activity changes, etc. Important for making sure UI elements work as intended

_We have been working to add UI testing to the project using espresso. Our main focus has been to ensure that the app travels from one activity to the next as intended._ 

Object-Oriented Design: Cons:

1)Both user and HabitList contain ArrayList of type Habit (redundant).

2)Habit contains HabitEventList. Your association represents a reverse whole-part relationship. Shouldn't the multiplicity be 1 to 1 instead of 1 to 0..*. Why do you need more than 1 ArrayList?

3)Some activities are disconnected. Is there a reason for that?

4)Maybe rename the MyHabitList to HabitListAdapter so that it is consistent.

Pros:

1)Clean and clear design.

2)Mostly correct associations and multiplicities.

_We have updated the UML class diagram to reflect the suggested changes, and have ensured there are no disconnected activities. At the time of project part 3, some activities were created but not in use yet, hence the disjoint._

Addressing Feedback: Addressed the feedbacks from Part2 properly.

_Great job team! Let's again aim to address all feedback from Project Part 3!_

UI Mockup & Tools: UI is attractive and easy to follow.

_Amazing UI team! Let's not change the user interface too much!_

Sprint Planning: Sprints are properly maintained on GitHub

_Thank you for attending all meetings! Let's aim for a similar meeting while we finish up the project!_

Tangible Demo: Demo covered what they accomplished so far for ProjectPart3. Advised to make an appealing plan for the final demo, and must remember that is going to be for 5 mins within which they have to sell their product.

_We have been making a plan for our demo style. We have discussed the style of the presentation we are more interested in using, and how to make our application look attractive for our peers as we present_

Tool Practice: Good use of GitHub tools. The only concern is to better organization of the WiKi is possible. Like in the HomePage of the Wiki there is no information about the app or the team that is working on the app. It should contain those and a brief overview of each section added in the Wiki.

_We have updated the wiki according to the suggestions. Including adding links to other sections of the wiki, as well as adding an app description_

Relative Quality: Above Average

_Amazing job team! Let's aim to be above average with our final project submission as well!_

# Feedback Addressed

OOP Design: We have made the necessary edits to our UML class diagram. We have removed many dangling classes. Initially, the reason we had those dangling classes was because we had the classes created, but had no information in them. Hence, there was no classes to link to and from. This should no longer be an issue. 

CodeBase: We have been working on the codebase to create a functional app. The reason this was not the case earlier is that we were initially unaware we needed a fully functional app for project part 3. Hence, we had individual sections of code tested and running, but nothing was connected make the app functionality seem to be lacking.

TestCase: We have added UI testing functionality for moving between activities. We did not initially have this for project part 3 because we were not aware it was a requirement for the project part 3. 