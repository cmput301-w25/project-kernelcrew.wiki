# Full UML(All Classes):
![image](https://github.com/user-attachments/assets/f7f49e31-d5de-4d92-8b6d-38e7220a616a)

```
@startuml
' Left to right for a more horizontal flow
left to right direction

' Increase DPI if needed
skinparam dpi 150

' Hide details for a cleaner overview
hide fields
hide methods

package "com.kernelcrew.moodapp.data" {
  enum Emotion {
    ANGER
    CONFUSION
    DISGUST
    FEAR
    HAPPINESS
    SADNESS
    SHAME
    SURPRISE
    ERROR
  }

  class MoodEvent
  class MoodEventProvider
  class MoodEventFilter
  class User
  class UserProvider
}

package "com.kernelcrew.moodapp.ui" {
  class MainActivity
  class BottomNavBarController
  class AuthHome
  class AuthSignIn
  class AuthSignUp
  class HomeFeed
  class MyProfile
  class MoodHistory
  class MoodDetails
  class EditMoodEvent
  class CreateMoodEvent
  class MoodEventForm
  class RequestFragment
  class FollowersFragment
  class FollowingFragment
  class MoodAdapter
  class MoodIconUtil
  class EmotionPickerFragment
}

' Show only the relationships (arrow labels are optional).
AuthSignIn --> FirebaseAuth : uses
AuthSignUp --> FirebaseAuth : uses
MyProfile --> UserProvider : uses
FollowersFragment --> UserProvider : uses
FollowingFragment --> UserProvider : uses
HomeFeed --> MoodEventProvider : listens
MoodDetails --> MoodEventProvider : fetches
EditMoodEvent --> MoodEventProvider : updates
CreateMoodEvent --> MoodEventProvider : creates
MoodEventForm --> EmotionPickerFragment : contains
BottomNavBarController --> NavigationBarView : manages
MoodAdapter --> MoodEvent : displays
RequestFragment --> FirebaseFirestore : modifies

' New relationships for filtering
HomeFeed --> MoodEventFilter : filterMoods (desc order)
MoodHistory --> MoodEventFilter : filterMoods (desc order)
@enduml
```

# Data Classes UML:
![image](https://github.com/user-attachments/assets/8ffc51d1-8196-4234-a8bc-ff6ae4dfde67)

```
@startuml
package "com.kernelcrew.moodapp.data" {

  ' Define the Emotion enum with its constants and abstract methods.
  enum Emotion {
    ANGER
    CONFUSION
    DISGUST
    FEAR
    HAPPINESS
    SADNESS
    SHAME
    SURPRISE
    ERROR
    --
    +getIconRes() : int
    +getColorRes() : int
    +toString() : String
  }

  ' MoodEvent class
  class MoodEvent {
    - id : String
    - uid : String
    - created : Date
    - emotion : Emotion
    - trigger : String
    - socialSituation : String
    - reason : String
    - photoUrl : String
    - latitude : Double
    - longitude : Double
    --
    +MoodEvent() 
    +MoodEvent(uid: String, emotion: Emotion, trigger: String, socialSituation: String, reason: String, photoUrl: String, latitude: Double, longitude: Double)
    +getId() : String
    +setId(id: String) : void
    +getUid() : String
    +setUid(uid: String) : void
    +getCreated() : Date
    +setCreated(created: Date) : void
    +getEmotion() : Emotion
    +setEmotion(emotionValue: String) : void
    +getTrigger() : String
    +setTrigger(trigger: String) : void
    +getSocialSituation() : String
    +setSocialSituation(socialSituation: String) : void
    +getReason() : String
    +setReason(reason: String) : void
    +getPhotoUrl() : String
    +setPhotoUrl(photoUrl: String) : void
    +getLatitude() : Double
    +setLatitude(latitude: Double) : void
    +getLongitude() : Double
    +setLongitude(longitude: Double) : void
  }

  ' MoodEventProvider singleton class
  class MoodEventProvider {
    - collection : CollectionReference
    - auth : FirebaseAuth
    - instance : MoodEventProvider
    --
    - MoodEventProvider()
    --
    +getInstance() : MoodEventProvider
    +insertMoodEvent(moodEvent: MoodEvent) : Task<Void>
    +updateMoodEvent(moodId: String, moodEvent: MoodEvent) : Task<Void>
    +getMoodEvent(id: String) : Task<MoodEvent>
    +addSnapshotListener(listener: EventListener<QuerySnapshot>) : void
  }

  ' User class
  class User {
    - name : String
    - followed : boolean
    --
    +User(name: String, followed: boolean)
    +getName() : String
    +isFollowed() : boolean
  }

  ' UserProvider singleton class
  class UserProvider {
    - db : FirebaseFirestore
    - instance : UserProvider
    --
    - UserProvider()
    --
    +getInstance() : UserProvider
    +fetchFollowers(uid: String) : Task<List<User>>
    +fetchFollowing(uid: String) : Task<List<User>>
    +addSnapshotListenerForUser(uid: String, listener: EventListener<DocumentSnapshot>) : void
  }

  ' MoodEventFilter class added to the UML
  class MoodEventFilter {
    - collectionReference : CollectionReference
    - emotions : List<Emotion>
    - userId : String
    - startDate : Date
    - endDate : Date
    - sortField : String
    - sortDirection : Query.Direction
    --
    + MoodEventFilter(collectionReference: CollectionReference)
    + MoodEventFilter(provider: MoodEventProvider)
    + addEmotion(emotion: Emotion) : MoodEventFilter
    + addEmotions(emotions: List<Emotion>) : MoodEventFilter
    + setDateRange(startDate: Date, endDate: Date) : MoodEventFilter
    + setSortField(field: String, direction: Query.Direction) : MoodEventFilter
    + setUser(userId: String) : MoodEventFilter
    + buildQuery() : Query
  }

  ' Association: MoodEvent uses Emotion
  MoodEvent --> Emotion : uses

  ' Association: MoodEventFilter uses Emotion
  MoodEventFilter --> Emotion : filters by

  ' Association: MoodEventFilter uses MoodEventProvider (for its constructor)
  MoodEventFilter --> MoodEventProvider : uses

}
@enduml
```

# UI Classes UML:
![image](https://github.com/user-attachments/assets/225d51aa-28a6-4ddc-9695-62304fefd24f)

'''
@startuml
package "com.kernelcrew.moodapp.ui" {
    class MainActivity {
        +onCreate(Bundle) : void
    }
    
    class BottomNavBarController {
        - navigationBar : NavigationBarView
        +bind(View) : void
        +onNavigationItemSelected(MenuItem) : boolean
    }
    
    class AuthHome
    class AuthSignIn
    class AuthSignUp
    
    class HomeFeed
    class MyProfile
    class MoodDetails
    class EditMoodEvent
    class CreateMoodEvent
    
    class MoodEventForm
    class RequestFragment
    class FollowersFragment
    class FollowingFragment
    
    class MoodAdapter
    class MoodIconUtil
    class EmotionPickerFragment
    
    AuthSignIn --> FirebaseAuth : uses
    AuthSignUp --> FirebaseAuth : uses
    MyProfile --> UserProvider : uses
    FollowersFragment --> UserProvider : uses
    FollowingFragment --> UserProvider : uses
    HomeFeed --> MoodEventProvider : listens to updates
    MoodDetails --> MoodEventProvider : fetches details
    EditMoodEvent --> MoodEventProvider : updates event
    CreateMoodEvent --> MoodEventProvider : creates event
    MoodEventForm --> EmotionPickerFragment : contains
    BottomNavBarController --> NavigationBarView : manages
    MoodAdapter --> MoodEvent : displays
    RequestFragment --> FirebaseFirestore : modifies requests
}
@enduml
'''
