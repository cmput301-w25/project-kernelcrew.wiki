<h3>Deliverables</h3>
<ol>
<li>Product Backlog:<br>Form the
 initial partial user stories into a backlog of the product's 
requirements. These requirements should be created as sub-issues of the User-story issues created and set up in the Issues tab for Part 1. For each user story and their requirements, estimate its size in story points, 
and denote its risk level (i.e., low, medium, or high). These 
requirements will likely evolve and should be maintained up-to-date 
throughout the project. Make sure they are numbered for easy reference. 
Note which stories will be released for the half-way checkpoint. Ensure that user stories don't map only to a single requirement, if it's a larger more ambiguous story, break it down into smaller components. Work with your assigned TA to figure out what that should look like. If all user stories are mapped to only a single requirement, there will be penalization.<br><br>You are also required to use GitHub's Project Milestone flag to indicate which issues will be completed by the Halfway Checkpoint which is our Project Part 3. Estimate at least 40% of the created issues to be completed by then, you <strong>will be marked</strong> on how well that plan was executed by Project Part 3.<br><br></li>
<li>User Interface Mockups and Storyboard Sequences:<br>Diagram
 the layout of your main user interface and major dialogs, with comments
 describing the important elements. Also, diagram storyboard sequences 
of using your application, with transitions between different states of 
the user interface, caused by the user manipulating the controls or 
providing input. Within the diagrams, reference the relevant 
requirements. Convincingly show all the requirements are covered.<br><br>A great industry-standard tool that we recommend for this task is <a href="https://www.figma.com/" target="_blank">Figma</a>.<br><br></li>
<li><strong>Object-Oriented Analysis</strong>:<br>Document
 your initial object-oriented analysis using CRC cards, focusing on the most important anticipated 
classes, their responsibilities, and collaborators. Easily accessible links to these should be present in the Wiki section of your project that was setup in Part 1.<br><br></li><li><strong>Tool use:</strong><br>Regular
 and consistent use of GitHub by all team members to share files for the
 project deliverables, to effectively track issues, and to manage tasks. You are also <strong>required </strong>to make meeting notes for meetings with all members involved (Meetings with your assigned TAs are also included in this task). The meeting notes have to be compiled and published on the Project's Wiki.&nbsp;&nbsp;</li></ol>
<ol>
</ol>

---
# Table of Contents
- [Project Part Two Milestone](https://github.com/cmput301-w25/project-kernelcrew/milestone/1)
  - [CRC Cards](#crc-cards)
  - [UI Mockups](#ui-mockups)
  - [Storyboard Sequences](#storyboard-sequences)
  - [Risk Level Mapping, Story Points Guide](https://github.com/cmput301-w25/project-kernelcrew/wiki/Risk-Level-Mapping,-Story-Points-Guide)

---

# CRC Cards

## Data Classes

All for classes which may end up being stored in the DB.

**Class**: Mood  
**Responsibility**: Store creation time, creator, emotional state, trigger, social situation, reason text, reason photo and location of a mood event  
**Collaborators**: DateTime, User (creator), EmotionalState, SocialSituation, Photo (reason photo), Location

**Class**: EmotionalState  
**Responsibility**: Enum of all possible emotional states  
**Collaborators**: Mood

**Class**: SocialSituation  
**Responsibility**: Enum of all possible social situations  
**Collaborators**: Mood

**Class**: Photo  
**Responsibility**: Hold the image data of a photo. Implement size checking for form validation. Can be displayed by a UI class  
**Collaborators**: Mood

**Class**: Location  
**Responsibility**: Geo-coordinates of a mood event which can be displayed on a map  
**Collaborators**: EventsMapCollection

**Class**: User  
**Responsibility**: Attributes of the user like username, list of followers/following and Mood History  
**Collaborators**: Mood

**Class**: User Profile  
**Responsibility**: Profile details such as username, profile analytics, count and the list of followers/following and recent mood events  
**Collaborators**: User, Mood

**Class**: Mood History  
**Responsibility**: Retrieves previous mood events of the user. Search and filter mood events.  
**Collaborators**: Mood, User, User Profile

**Class**: Mood Feed  
**Responsibility**: Responsible for displaying feed of moods (default sorted by most recent first)  
**Collaborators**: Mood, User

**Class**: ConnectionStatus  
**Responsibility**: Stores the user’s online/offline status.  
**Collaborators**: OfflineDialogFragment, OnlineDialogFragment

**Class**: CurrentFiltersMoodHistoryList  
**Responsibility**: Store current filters of mood history list.  
**Collaborators**: EventsMap

**Class**: CurrentFiltersMoodFollowingList  
**Responsibility**: Store current filters of mood following list.  
**Collaborators**: EventsMap

**Class**: EventsMapCollection  
**Responsibility**: Manages the events currently stored on the map in the database.  
**Collaborators**: EventsMap 

**Class**: MapSelection  
**Responsibility**: Stores the participant’s specified map type, either a map of the mood events (showing their
emotional states) from the participant’s filtered mood history list (that have locations), or a map of the mood events (showing their emotional states and the username) from the participant’s filtered mood following list (that have locations), or a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of the participant’s current location.  
**Collaborators**: EventsMap

**Class**: DefaultMap  
**Responsibility**: Gets Google maps data from Google Maps API.  
**Collaborators**: EventsMap

**Class**: EventsMap  
**Responsibility**: Overlays the coordinates of each mood event with the default map. Does not work if the user is offline.  
**Collaborators**: DefaultMap, CurrentFiltersMoodHistoryList, CurrentFiltersMoodFollowingList, MapSelection

## DB Model Classes

Classes responsible for managing changes to db collections.

**Class**: MoodCollection  
**Responsibility**: Manages the mood collection in firebase  
**Collaborators**: Mood

**Class**: UserCollection  
**Responsibility**: Manages the number of users in firebase  
**Collaborators**: User

**Class**: FollowersFollowingManager  
**Responsibility**: Manages the list of number of followers/following of user in firebase  
**Collaborators**: User

**Class**: OfflineManager  
**Responsibility**: Manages the data if the user goes offline  
**Collaborators**: ConnectionStatus

**Class**: AuthManager  
**Responsibility**: Handles authenticating the user, validating credentials, and manages salting new information. Also could handle sessions so that user is not required to login every time they open the application. Also populates/creates a user class possibly with required info  
**Collaborators**: User

## UI Classes

Classes responsible for driving the UI. (Activities, Fragments, Adapters, etc.)

**Class**: InitialScreen  
**Responsibility**: Simply displays options to either SignInScreen or SignUpScreen.  
**Collaborators**: SignInScreen, SignUpScreen

**Class**: SignInScreen  
**Responsibility**: Allows the user to sign in. Lets the user input a username/email and if there is a “@” symbol, it decides whether to label it as a username or an email address and invokes the correct method to Authenticate.  
**Collaborators**: NavigationController, AuthManager

**Class**: SignUpScreen  
**Responsibility**: Takes inputs from the user and on click of the sign up button.  
**Collaborators**: NavigationController, AuthManager

**Class**: CreateMoodEventActivity  
**Responsibility**: Manages the page which is used to create a new mood event  
**Collaborators**: Mood, MoodCollection, MoodEventFormFragment

**Class**: EditMoodEventActivity  
**Responsibility**: Manages the page which is used to edit an existing mood event  
**Collaborators**: Mood, MoodCollection, MoodEventFormFragment

**Class**: MoodEventFormFragment  
**Responsibility**: Fragment which manages the mood event form field for the CreateMoodEventActivity and EditMoodEventActivity pages  
**Collaborators**: Mood, MoodCollection

**Class**: DeleteMoodEventDialogFragment  
**Responsibility**: Dialog which asks for confirmation before deleting the user  
**Collaborators**: MoodCollection

**Class**: UserProfileActivity  
**Responsibility**: Manages the user profile page  
**Collaborators**: User, User Collection, MoodHistoryFragment, MoodCollection, FollowersFollowingFragment

**Class**: MoodHistoryFragment  
**Responsibility**: Dialog which displays list of previous mood events  
**Collaborators**: Mood History, MoodCollection

**Class**: FollowersFollowingFragment  
**Responsibility**: Dialog which displays list of previous mood events, allows navigation to other users
**Collaborators**: User, UserCollection, FollowersFollowing Manager

**Class**: SearchFragment  
**Responsibility**: Dialog which displays a search bar for filtering mood history, passes results back to it  
**Collaborators**: Mood, MoodHistoryFragment, EmotionalState

**Class**: MoodFeedFragment  
**Responsibility**: Dialog which displays a list of moods on the home page  
**Collaborators**: Mood, SearchFragment, CreateMoodEventActivity, MoodHistoryFragment, UserProfileActivity, MoodDetailsFragment

**Class**: MoodDetailsFragment  
**Responsibility**: Dialog which displays details of the selected mood  
**Collaborators**: Mood, MoodFeedFragment, EditMoodEventActivity

**Class**: FilterFragment  
**Responsibility**: Dialog in which user can filter moods using various filters  
**Collaborators**: Filter, Mood, DateTime

**Class**: DisplayFilteredMoodFragment  
**Responsibility**: Dialog in which user can view the filtered moods as a list  
**Collaborators**: Mood, SearchFragment, CreateMoodEventActivity, MoodHistoryFragment, UserProfileActivity, MoodDetailsFragment, Filter, MoodDetailsFragment

**Class**: UnsavedChangesDialogFragment  
**Responsibility**: Dialog shown when user attempts to leave an edit screen with unsaved changes.  
**Collaborators**: EditMoodEventActivity

**Class**: OfflineDialogFragment  
**Responsibility**:  Informs the user they have gone offline.  
**Collaborators**: ConnectionStatus and OfflineManager

**Class**: OnlineDialogFragment  
**Responsibility**:  Informs the user they have gone online.  
**Collaborators**: ConnectionStatus and OfflineManager

**Class**: MyMoodMapActivity  
**Responsibility**: Displays the user’s own mood events on a map.  
**Collaborators**: ConnectionStatus and OfflineManager

**Class**: ParticipantsMapActivity  
**Responsibility**:  Displays other users mood events on a map. Toggle between “My Moods,” “Most recent participants’ moods,” “My following list.”
**Collaborators**: MoodCollection, FilterFragment, FollowersFollowing Manager 

**Class**: EventMapFragment  
**Responsibility**: Displays mood events map.  
**Collaborators**: EventsMapCollection, EventsMap

---

# UI Mockups

## Mega-Sreenshot (The Whole Thing)

![Frame 2](https://github.com/user-attachments/assets/53d7821e-83cd-4923-841a-2b728b6bb6e4)

## Login Authentication

<img width="1036" alt="image" src="https://github.com/user-attachments/assets/2fc64258-9be0-470b-9d7c-2cef90f5ed75" />

## Mood Event Form

### Mood Event Emotional State Picker

![Image](https://github.com/user-attachments/assets/9926feeb-f454-4ed7-b2be-d7dbb5909e5a)

### Create Mood Event Page

![Image](https://github.com/user-attachments/assets/ced3842e-b77a-4089-a06d-6bf1fa71c1ce)
![Image](https://github.com/user-attachments/assets/2c5106b2-2c50-460c-9e02-1c73c9b98298)
![Image](https://github.com/user-attachments/assets/90e5a3f5-921a-4271-a15a-1c2fb7d8c198)
![Image](https://github.com/user-attachments/assets/0849d402-20d6-4b18-ac3f-0249f8a0118d)

### Edit Mood Event Page

Similar to the Mood Event Page, however fields will be pre-filled.

![Image](https://github.com/user-attachments/assets/388b2abe-b704-4fbe-891f-8e6060195d02)
![Image](https://github.com/user-attachments/assets/05908e1e-b97a-45f5-bb4d-0afe3bcdd8bd)
![Image](https://github.com/user-attachments/assets/86a9dadc-957d-437c-a3bf-46ea312de49b)

## Dialogs

### Delete Mood Event Confirmation Dialog

This is the dialog to show when trying to delete a mood event.

![Image](https://github.com/user-attachments/assets/e1ba6a84-381c-4d6b-be4e-4c618eb3566e)

### Cancel Mood Event Adding or Editing Confirmation Dialog

<img width="660" alt="image" src="https://github.com/user-attachments/assets/7288cb40-905d-49fb-a7ce-8f48fdedfec5" />

### Offline Edits Confirmation
![image](https://github.com/user-attachments/assets/bbacc0d1-64a8-422e-9338-04f160c9a27c)

### General Offline Dialogs
<img width="875" alt="image" src="https://github.com/user-attachments/assets/42039fba-fc37-4c05-b7a4-d2921f5f35e1" />

### Mood Maps
<img width="1475" alt="image" src="https://github.com/user-attachments/assets/3ed545c1-b851-4f86-bf5f-6cb7dadf37b3" />

### User Profile, Mood History, Mood Following List, Mood Followers List, User Mood History, New Follow Request Dialog, Unfollow Confirmation Dialog
<img width="1478" alt="image" src="https://github.com/user-attachments/assets/bfdb4636-a6af-4dcc-a343-a8832567bf25" />

### Mood Feed Screen
<img width="560" alt="image" src="https://github.com/user-attachments/assets/ccb63843-2288-4c3f-a1c0-d4385e8d4aeb" />

### Filters
<img width="593" alt="image" src="https://github.com/user-attachments/assets/6fccafa6-42d2-4649-996b-a4b3cba815b3" />

---

# Storyboard Sequences
## Requirement to Story Mapping

[US 01.01.01](#create-mood-event)
[US 01.02.01](#create-mood-event)
[US 01.03.01](#create-mood-event)
[US 01.04.01](#profile-followers-and-my-mood-history)
[US 01.05.01](#edit-mood-event)
[US 01.06.01](#delete-mood-event)

[US 02.01.01](#create-mood-event)
[US 02.02.01](#create-mood-event)
[US 02.03.01](#create-mood-event)
[US 02.04.01](#create-mood-event)

[US 03.01.01](#authentication-accounts-and-profile)

[US 04.01.01](#profile-followers-and-my-mood-history)
[US 04.02.01](#profile-followers-and-my-mood-history)
[US 04.03.01](#profile-followers-and-my-mood-history)
[US 04.04.01](#profile-followers-and-my-mood-history)

[US 05.01.01](#mood-map-view)
[US 05.02.01](#profile-followers-and-my-mood-history)
[US 05.03.01](#mood-event-feed)
[US 05.04.01](#mood-event-feed)
[US 05.05.01](#mood-event-feed)
[US 05.06.01](#mood-event-feed)

[US 06.01.01](#create-mood-event)
[US 06.02.01](#mood-map-view)
[US 06.03.01](#mood-map-view)
[US 06.04.01](#mood-map-view)

[US 07.01.01](#changes-in-connectivity)
(US 07.01.01 is also shown in [Edit Mood Event](#edit-mood-event))

## Project Part 2 - Figma UI

<img width="1387" alt="image" src="https://github.com/user-attachments/assets/d859c0c9-d720-42dc-99f5-69fc31708cc4" />


## Create Mood Event

<img width="493" alt="image" src="https://github.com/user-attachments/assets/84b18ca1-b249-486f-91ad-314bb0191456" />

Mood events can be created using the "+" floating action button on the home page. Upon completing the form, the new mood event is added to the mood event list (US 01.01.01).

The emotional state can be selected using the mood picker at the start of the form (US 01.02.01). These emoticons and their colors are consistent across all pages (US 01.03.01).

Optionally, the user may express the reason for a mood event using a textual description (US 02.01.01) and/or with an image (US 02.02.01) -- the image must be no larger than 64 KiB (US 02.03.01).

Optionally, the user may set the social situation of the mood event using the dropdown (US 02.04.01).

Optionally, the user may attach their location to the mood event using the location selector (US 06.01.01).

## Edit Mood Event

<img width="770" alt="image" src="https://github.com/user-attachments/assets/a76fb638-bc6e-4280-838f-738867310782" />

A mood event can be edited by viewing the event and then pressing "edit mood". This will open the edit mood event form. When changes are made and "submit" is pressed (US 01.05.01).

If the user is offline, they will be shown a dialog warning them of that but will still let the user make the change to sync later (US 07.01.01).

## Delete Mood Event

<img width="525" alt="image" src="https://github.com/user-attachments/assets/63523c3d-ff0c-48fc-97ac-42232c3e82ba" />

A mood event can be deleted by viewing the event and then pressing "delete". This will open the delete mood confirmation dialog. If the deletion is confirmed, the mood event will be deleted from the system (US 01.06.01).

## Authentication, Accounts and Profile

<img width="611" alt="image" src="https://github.com/user-attachments/assets/aa23201a-659a-4a05-ab15-253705e0db8d" />

When launching the app, a user may create a new account or sign in with an existing account. Part of the account is the user's unique username selected when creating an account (US 03.01.01).

The user can access their profile page to review their unique username from the home page.

## Profile, Followers and My Mood History

<img width="531" alt="image" src="https://github.com/user-attachments/assets/0850548c-1309-45ea-9eea-4f0b555a0aa7" />

Users can view their followers and all the other users they follow from their profile page. They can unfollow specific users. The user can also see the mood histories of other specific users.

If a user has received a follow request, they must accept that request before the requester can follow them (US 05.02.01).

Users can view their own mood history in reverse chronological order on the my mood history page (US 04.01.01).

In the my mood history page, users can filter the mood events by date, emotional state and reason (US 04.02.01, US 04.03.01, US 04.04.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01).

## Changes in connectivity

![image](https://github.com/user-attachments/assets/b0169ca4-e360-46a7-b283-7792f073a57f)

If the user is offline, they will be shown a dialog warning them of that (US 07.01.01).

## Mood Event Feed

<img width="557" alt="image" src="https://github.com/user-attachments/assets/5520ff00-4a2c-4887-b34d-91c4ef807433" />

Users can view the mood events of all the users they follow as a feed sorted in reverse chronological order (US 05.03.01).

This feed can be filtered by date, emotional state and reason (US 05.04.01, US 05.05.01, US 05.06.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01).

## Mood Map View

<img width="839" alt="image" src="https://github.com/user-attachments/assets/4026d16e-1161-4859-bf78-93d7964fd00e" />

Users can view a map of their own mood events using the "my moods" option (US 06.02.01).

Users can view a map of their following's mood events using the "my following list" option (US 06.03.01).

Users can view a map of all nearby mood events (within 5km) using the "most recent participants' moods" option (US 06.04.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01). I can then view the profile page of the creator of that mood event and request to follow that user (US 05.01.01).