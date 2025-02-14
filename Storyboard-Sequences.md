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

<img width="515" alt="image" src="https://github.com/user-attachments/assets/6facd2b0-21a1-4f74-8696-89e2afb5535c" />

Mood events can be created using the "+" floating action button on the home page. Upon completing the form, the new mood event is added to the mood event list (US 01.01.01).

The emotional state can be selected using the mood picker at the start of the form (US 01.02.01). These emoticons and their colors are consistent across all pages (US 01.03.01).

Optionally, the user may express the reason for a mood event using a textual description (US 02.01.01) and/or with an image (US 02.02.01) -- the image must be no larger than 64 KiB (US 02.03.01).

Optionally, the user may set the social situation of the mood event using the dropdown (US 02.04.01).

Optionally, the user may attach their location to the mood event using the location selector (US 06.01.01).

# Edit Mood Event

<img width="941" alt="image" src="https://github.com/user-attachments/assets/c50a6426-1e25-4c89-be73-d511828a93e2" />

A mood event can be edited by viewing the event and then pressing "edit mood". This will open the edit mood event form. When changes are made and "submit" is pressed (US 01.05.01).

If the user is offline, they will be shown a dialog warning them of that but will still let the user make the change to sync later (US 07.01.01).

# Delete Mood Event

<img width="795" alt="image" src="https://github.com/user-attachments/assets/17a5b4b2-a999-4bdd-a049-3258e96df1ce" />

A mood event can be deleted by viewing the event and then pressing "delete". This will open the delete mood confirmation dialog. If the deletion is confirmed, the mood event will be deleted from the system (US 01.06.01).

# Authentication, Accounts and Profile

<img width="628" alt="image" src="https://github.com/user-attachments/assets/46ed16b5-9503-4dd6-a608-11a2f81d2a7f" />

When launching the app, a user may create a new account or sign in with an existing account. Part of the account is the user's unique username selected when creating an account (US 03.01.01).

The user can access their profile page to review their unique username from the home page.

# Profile, Followers and My Mood History

<img width="767" alt="image" src="https://github.com/user-attachments/assets/d16ef90b-fc8e-46e8-90e6-2b6ca8f2ea9f" />

Users can view their followers and all the other users they follow from their profile page. They can unfollow specific users. The user can also see the mood histories of other specific users.

If a user has received a follow request, they must accept that request before the requester can follow them (US 05.02.01).

Users can view their own mood history in reverse chronological order on the my mood history page (US 04.01.01).

In the my mood history page, users can filter the mood events by date, emotional state and reason (US 04.02.01, US 04.03.01, US 04.04.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01).

# Changes in connectivity

![image](https://github.com/user-attachments/assets/b0169ca4-e360-46a7-b283-7792f073a57f)

If the user is offline, they will be shown a dialog warning them of that (US 07.01.01).

# Mood Event Feed

<mood event feed story>

Users can view the mood events of all the users they follow as a feed sorted in reverse chronological order (US 05.03.01).

This feed can be filtered by date, emotional state and reason (US 05.04.01, US 05.05.01, US 05.06.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01).

# Mood Map View

<img width="862" alt="image" src="https://github.com/user-attachments/assets/48fc2d87-3730-4642-80a5-ab49f6712973" />

Users can view a map of their own mood events using the "my moods" option (US 06.02.01).

Users can view a map of their following's mood events using the "my following list" option (US 06.03.01).

Users can view a map of all nearby mood events (within 5km) using the "most recent participants' moods" option (US 06.04.01).

Clicking on a mood event, users can view all the details for that event (US 01.04.01). I can then view the profile page of the creator of that mood event and request to follow that user (US 05.01.01).