# Requirement to Story Mapping

[US 01.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 01.02.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 01.03.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 01.04.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#profile-followers-and-my-mood-history)
[US 01.05.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#edit-mood-event)
[US 01.06.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#delete-mood-event)

[US 02.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 02.02.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 02.03.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 02.04.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)

[US 03.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#authentication-accounts-and-profile)

[US 04.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#profile-followers-and-my-mood-history)
[US 04.02.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#profile-followers-and-my-mood-history)
[US 04.03.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#profile-followers-and-my-mood-history)
[US 04.04.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#profile-followers-and-my-mood-history)

[US 05.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-map-view)
[US 05.02.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#profile-followers-and-my-mood-history)
[US 05.03.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-event-feed)
[US 05.04.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-event-feed)
[US 05.05.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-event-feed)
[US 05.06.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-event-feed)

[US 06.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#create-mood-event)
[US 06.02.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-map-view)
[US 06.03.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-map-view)
[US 06.04.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#mood-map-view)

[US 07.01.01](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#changes-in-connectivity)
(US 07.01.01 is also shown in [Edit Mood Event](https://github.com/cmput301-w25/project-kernelcrew/wiki/Storyboard-Sequences#edit-mood-event))

# Project Part 2 - Figma UI

<img width="1387" alt="image" src="https://github.com/user-attachments/assets/d859c0c9-d720-42dc-99f5-69fc31708cc4" />



# Create Mood Event

<img width="493" alt="image" src="https://github.com/user-attachments/assets/84b18ca1-b249-486f-91ad-314bb0191456" />

Mood events can be created using the "+" floating action button on the home page. Upon completing the form, the new mood event is added to the mood event list (US 01.01.01).

The emotional state can be selected using the mood picker at the start of the form (US 01.02.01). These emoticons and their colors are consistent across all pages (US 01.03.01).

Optionally, the user may express the reason for a mood event using a textual description (US 02.01.01) and/or with an image (US 02.02.01) -- the image must be no larger than 64 KiB (US 02.03.01).

Optionally, the user may set the social situation of the mood event using the dropdown (US 02.04.01).

Optionally, the user may attach their location to the mood event using the location selector (US 06.01.01).

# Edit Mood Event

<img width="770" alt="image" src="https://github.com/user-attachments/assets/a76fb638-bc6e-4280-838f-738867310782" />

A mood event can be edited by viewing the event and then pressing "edit mood". This will open the edit mood event form. When changes are made and "submit" is pressed (US 01.05.01).

If the user is offline, they will be shown a dialog warning them of that but will still let the user make the change to sync later (US 07.01.01).

# Delete Mood Event

<img width="525" alt="image" src="https://github.com/user-attachments/assets/63523c3d-ff0c-48fc-97ac-42232c3e82ba" />

A mood event can be deleted by viewing the event and then pressing "delete". This will open the delete mood confirmation dialog. If the deletion is confirmed, the mood event will be deleted from the system (US 01.06.01).

# Authentication, Accounts and Profile

<img width="611" alt="image" src="https://github.com/user-attachments/assets/aa23201a-659a-4a05-ab15-253705e0db8d" />

When launching the app, a user may create a new account or sign in with an existing account. Part of the account is the user's unique username selected when creating an account (US 03.01.01).

The user can access their profile page to review their unique username from the home page.

# Profile, Followers and My Mood History

<img width="531" alt="image" src="https://github.com/user-attachments/assets/0850548c-1309-45ea-9eea-4f0b555a0aa7" />

Users can view their followers and all the other users they follow from their profile page. They can unfollow specific users. The user can also see the mood histories of other specific users.

If a user has received a follow request, they must accept that request before the requester can follow them (US 05.02.01).

Users can view their own mood history in reverse chronological order on the my mood history page (US 04.01.01).

In the my mood history page, users can filter the mood events by date, emotional state and reason (US 04.02.01, US 04.03.01, US 04.04.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01).

# Changes in connectivity

![image](https://github.com/user-attachments/assets/b0169ca4-e360-46a7-b283-7792f073a57f)

If the user is offline, they will be shown a dialog warning them of that (US 07.01.01).

# Mood Event Feed

<img width="557" alt="image" src="https://github.com/user-attachments/assets/5520ff00-4a2c-4887-b34d-91c4ef807433" />

Users can view the mood events of all the users they follow as a feed sorted in reverse chronological order (US 05.03.01).

This feed can be filtered by date, emotional state and reason (US 05.04.01, US 05.05.01, US 05.06.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01).

# Mood Map View

<img width="839" alt="image" src="https://github.com/user-attachments/assets/4026d16e-1161-4859-bf78-93d7964fd00e" />

Users can view a map of their own mood events using the "my moods" option (US 06.02.01).

Users can view a map of their following's mood events using the "my following list" option (US 06.03.01).

Users can view a map of all nearby mood events (within 5km) using the "most recent participants' moods" option (US 06.04.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01). I can then view the profile page of the creator of that mood event and request to follow that user (US 05.01.01).