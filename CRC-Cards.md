# Data Classes

All for classes which may end up being stored in the DB.

**Class**: Mood \
**Responsibility**: Store creation time, creator, emotional state, trigger, social situation, reason text, reason photo and location of a mood event \
**Collaborators**: DateTime, User (creator), EmotionalState, SocialSituation, Photo (reason photo), Location

**Class**: EmotionalState \
**Responsibility**: Enum of all possible emotional states \
**Collaborators**: Mood

**Class**: SocialSituation \
**Responsibility**: Enum of all possible social situations \
**Collaborators**: Mood

**Class**: Photo \
**Responsibility**: Hold the image data of a photo. Implement size checking for form validation. Can be displayed by a UI class (TODO: which?) \
**Collaborators**: Mood

**Class**: Location \
**Responsibility**: Geo-coordinates of a mood event which can be displayed on a map \
**Collaborators**: EventsMapCollection

**Class**: User \
**Responsibility**: Attributes of the user like username, list of followers/following and Mood History \
**Collaborators**: Mood

**Class**: User Profile \
**Responsibility**: Profile details such as username, profile analytics, count and the list of followers/following and recent mood events \
**Collaborators**: User, Mood

**Class**: Mood History \
**Responsibility**: Retrieves previous mood events of the user. Search and filter mood events. \
**Collaborators**: Mood, User, User Profile

**Class**: Mood Feed \
**Responsibility**: Responsible for displaying feed of moods (default sorted by most recent first) \
**Collaborators**: Mood, User


# DB Model Classes

Classes responsible for managing changes to db collections.

**Class**: MoodCollection \
**Responsibility**: Manages the mood collection in firebase \
**Collaborators**: Mood

**Class**: UserCollection \
**Responsibility**: Manages the number of users in firebase \
**Collaborators**: User

**Class**: Followers/Following Manager \
**Responsibility**: Manages the list of number of followers/following of user in firebase \
**Collaborators**: User

**Class**: OfflineManager \
**Responsibility**: Manages the data if the user goes offline \
**Collaborators**: ConnectionStatus

**Class**: AuthManger \
**Responsibility**: Handles authenticating the user, validating credentials, and manages salting new information. Also could handle sessions so that user is not required to login every time they open the application. Also populates/creates a user class possibly with required info? \
**Collaborators**: User

# UI Classes

Classes responsible for driving the UI. (Activities, Fragments, Adapters, etc.)

**Class**: InitialScreen \
**Responsibility**: Simply displays options to either SignInScreen or SignUpScreen. \
**Collaborators**: SignInScreen, SignUpScreen

**Class**: SignInScreen \
**Responsibility**: Allows the user to sign in. Lets the user input a username/email and if there is a “@” symbol, it decides whether to label it as a username or an email address and invokes the correct method to Authenticate. \
**Collaborators**: NavigationController, AuthManager

**Class**: SignUpScreen \
**Responsibility**: Takes inputs from the user and on click of the sign up button. \
**Collaborators**: NavigationController, AuthManager

**Class**: CreateMoodEventActivity \
**Responsibility**: Manages the page which is used to create a new mood event \
**Collaborators**: Mood, MoodCollection, MoodEventFormFragment

**Class**: EditMoodEventActivity \
**Responsibility**: Manages the page which is used to edit an existing mood event \
**Collaborators**: Mood, MoodCollection, MoodEventFormFragment

**Class**: MoodEventFormFragment \
**Responsibility**: Fragment which manages the mood event form field for the CreateMoodEventActivity and EditMoodEventActivity pages \
**Collaborators**: Mood, MoodCollection

**Class**: DeleteMoodEventDialogFragment \
**Responsibility**: Dialog which asks for confirmation before deleting the user \
**Collaborators**: MoodCollection

**Class**: UserProfileActivity \
**Responsibility**: Manages the user profile page \
**Collaborators**: User, User Collection, MoodHistoryFragment, MoodCollection, Followers/FollowingFragment

**Class**: MoodHistoryFragment \
**Responsibility**: Dialog which displays list of previous mood events \
**Collaborators**: Mood History, MoodCollection

**Class**: Followers/FollowingFragment \
**Responsibility**: Dialog which displays list of previous mood events, allows navigation to other users
**Collaborators**: User, UserCollection, Followers/Following Manager

**Class**: MoodHistoryFragment \
**Responsibility**: Dialog which displays list of previous mood events \
**Collaborators**: Mood History, MoodCollection

**Class**: SearchFragment \
**Responsibility**: Dialog which displays a search bar for filtering mood history, passes results back to it \
**Collaborators**: Mood, MoodHistoryFragment, EmotionalState

**Class**: MoodFeedFragment \
**Responsibility**: Dialog which displays a list of moods on the home page \
**Collaborators**: Mood, SearchFragment, CreateMoodEventActivity, MoodHistoryFragment, UserProfileActivity, MoodDetailsFragment

**Class**: MoodDetailsFragment \
**Responsibility**: Dialog which displays details of the selected mood \
**Collaborators**: Mood, MoodFeedFragment, EditMoodEventActivity

**Class**: FilterFragment \
**Responsibility**: Dialog in which user can filter moods using various filters \
**Collaborators**: Filter, Mood, DateTime

**Class**: DisplayFilteredMoodFragment \
**Responsibility**: Dialog in which user can view the filtered moods as a list \
**Collaborators**: Mood, SearchFragment, CreateMoodEventActivity, MoodHistoryFragment, UserProfileActivity, MoodDetailsFragment, Filter, MoodDetailsFragment

**Class**: UnsavedChangesDialogFragment \
**Responsibility**: Dialog shown when user attempts to leave an edit screen with unsaved changes. \
**Collaborators**: EditMoodEventActivity

**Class**: UnsavedChangesDialogFragment \
**Responsibility**: Dialog shown when user attempts to leave an edit screen with unsaved changes. \
**Collaborators**: EditMoodEventActivity

**Class**: OfflineDialogFragment \
**Responsibility**:  Informs the user they have gone offline. \
**Collaborators**: ConnectionStatus and OfflineManager

**Class**: OnlineDialogFragment \
**Responsibility**:  Informs the user they have gone online. \
**Collaborators**: ConnectionStatus and OfflineManager

**Class**: MyMoodMapActivity \
**Responsibility**: Displays the user’s own mood events on a map. \
**Collaborators**: ConnectionStatus and OfflineManager

**Class**: ParticipantsMapActivity \
**Responsibility**:  Displays other users mood events on a map. Toggle between “My Moods,” “Most recent participants’ moods,” “My following list.” (?) \
**Collaborators**: MoodCollection, FilterFragment, Followers/Following Manager 


## CRC Cards for Geolocation/Maps and Offline Behaviour

# Data Classes:

**Class**: MapSelection \
**Responsibility**: Stores the participant’s specified map type, either a map of the mood events (showing their
emotional states) from the participant’s filtered mood history list (that have locations), or a map of the mood events (showing their emotional states and the username) from the participant’s filtered mood following list (that have locations), or a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of the participant’s current location. \
**Collaborators**: EventsMap

**Class**: DefaultMap \
**Responsibility**: Gets Google maps data from Google Maps API. \
**Collaborators**: EventsMap

**Class**: EventsMap \
**Responsibility**: Overlays the coordinates of each mood event with the default map. Does not work if the user is offline. \
**Collaborators**: DefaultMap, CurrentFiltersMoodHistoryList, CurrentFiltersMoodFollowingList, MapSelection

# DB Classes:

**Class**: EventsMapCollection \
**Responsibility**: Manages the events currently stored on the map in the database. \
**Collaborators**: EventsMap 

# Fragments:

**Class**: EventMapFragment \
**Responsibility**: Displays mood events map. \
**Collaborators**: EventsMapCollection, EventsMap

# Filtering:

# Data Classes:

**Class**: CurrentFiltersMoodHistoryList \
**Responsibility**: Store current filters of mood history list. \
**Collaborators**: EventsMap

**Class**: CurrentFiltersMoodFollowingList \
**Responsibility**: Store current filters of mood following list. \
**Collaborators**: EventsMap

# Offline/Online Status:

# Data Classes:

**Class**: ConnectionStatus \
**Responsibility**: Stores the user’s online/offline status. \
**Collaborators**: OfflineDialogFragment, OnlineDialogFragment

# Fragments:

**Class**: OfflineDialogFragment \
**Responsibility**: Dialog which lets the user know they are offline. \
Collaborators: ConnectionStatus

**Class**: OnlineDialogFragment \
**Responsibility**: Dialog which lets the user know they are online. \
**Collaborators**: ConnectionStatus

