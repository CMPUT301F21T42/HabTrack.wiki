## Updated/new requirements
* Update the backlog
* Re-evaluate story points

### Habit
* **US 01.01.01** [updated]
As a doer, I want to add a habit, giving it a brief title, reason, date to start, and whether it is public or private.
* **US 01.05.01** [updated]
As a doer, I want to delete a habit of mine, and any corresponding habit events.
* **US 01.08.02** [new]
As a doer, I want to manually reorder habits on my list of habits. - 3 s.p. Low Risk

### Habit Events
* **US 02.03.02** [new]
As a doer, I want the photograph for a habit event to be taken with the camera within the app. - 5 s.p. Medium Risk

### Habit Following and Sharing
* **US 05.01.01** [updated]
As a doer, I want to ask another doer to follow all their public habits.
* **US 05.02.01** [updated]
As a doer, I want to grant or deny another doer permission to follow all my public habits.
* **US 05.03.01** [updated]
As a doer, I want to view the public habits and visual indicators of the other doers I am granted to follow.

### Geolocation and Maps
* **US 06.01.01** [updated]
As a doer, I want a habit event to have an optional location to record where it happened.
* **US 06.01.02** [new]
As a doer, I want the location for a habit event to be specified using a map within the app, with the current phone position as the default location. - 5 s.p. Medium Risk

#### Total story points after re-evaluation = 77

### Story points completed
* US 01.01.01 - 2 s.p.
* US 01.02.01 - 2 s.p.
* US 01.06.01 - 1 s.p.
* US 03.01.01 - 8 s.p.

#### velocity = 13

## This week's plan
* UML class diagram
* Edit ui mockups and storyboard to reflect changes

### Raunak, Wendy - Habit
 - 2 s.p. - add privacy attribute - make the startDate uneditable after it is set
* US 01.03.01 - 2 s.p. - finish up ui testing
* US 01.04.01 - 3 s.p. - finish up ui testing
* US 01.05.01 - 2 s.p. - link with habit event
* US 01.07.01 - 5 s.p. - finish up ui testing
* US 01.08.01 - 1 s.p. - finish up ui testing
* US 01.08.02 - 3 s.p.

### Revanth, Jasmine - Habit Event
* US 02.01.01 - 2 s.p.
* US 02.02.01 - 1 s.p.
* US 02.04.01 - 2 s.p.
* US 02.05.01 - 3 s.p.
* US 02.06.01 - 2 s.p.

#### Assigned story points = 26 / Outstanding story points = 77 - 13 = 64

## Minutes
* Log daily "stand-up" on [GitHub Discussions](https://github.com/CMPUT301F21T42/HabTrack/discussions)
* Feedback from Jill:
  * Consider using individual branches for every member instead of for each part of the project
    * What we decided to do: create a sub-branch whenever we need to make changes, and delete after merging
  * Part 2 feedbacks through email by the weekend

## Questions/Clarifications
* Javadoc issues: what format? errors when generating? Raunak is going to ask Ken about it.
* Do we need to make a video for the prototype demo? Not needed.
* Is it ok to use Realtime database instead of Firestore database? Have to use **Firestore database**.
* Where to store habit events? As children of the user, or children of a habit? Children of habit.
* Unique identifier for user: email alone is fine.
* Database for testing: does not need to be a separate database.
