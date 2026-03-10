**Project Part 3 Sprint**
Last updated: 03/08

| Group Member(s) | Area | Tasks | Dependencies | Deliverable |
| ----- | ----- | ----- | ----- | ----- |
|  | Firebase / Backend | Set up Firestore collections (users, events, waitingList). Create FirebaseService, UserRepository, EventRepository. | None | Working database connection |
| Andrew | Models | Create model classes: UserProfile, Event, WaitingListEntry. Add fields, constructors, getters, Javadoc. | None | Model layer ready |
| Jayden | Navigation / Profile | Implement MainActivity, navigation structure, and ProfileFragment to show/edit user profile. | UserRepository | Basic app navigation |
|  | Event Backend | Implement Firestore CRUD methods: createEvent(), getEvents(), getEventById(). | Firebase setup | Event repository working |
| Jayden | Event UI | Create EventListActivity with RecyclerView displaying events from Firestore. | EventRepository | Event list visible in app |
|  | Event Details UI | Create EventDetailsActivity. Display event info and add **Join Waiting List**button. | EventListActivity | Event detail screen |
|  | Backend Testing | Test Firestore reads/writes for users and events. Fix indexes or schema issues. | Firestore structure | Stable backend |
|  | Waiting List Logic | Implement joinWaitingList(), leaveWaitingList(), getWaitingListCount()in WaitingListRepository. | Event model | Waiting list backend |
|  | UI Integration | Connect **Join Waiting List** button to Firestore logic. | WaitingListRepository | Users can join events |
|  | Organizer Feature | Create CreateEventActivitywith form fields and connect to createEvent(). | EventRepository | Event creation working |
|  | Organizer UI | Create WaitingListActivity to show entrants for an event. | WaitingListRepository | Waiting list viewer |
|  | Testing | Write unit tests for models (EventTest, UserProfileTest, WaitingListEntryTest) and repository logic. | Core features done | Runnable tests |
|  | Documentation | Update UML diagram, backlog, UI mockups, and prepare demo. Ensure GitHub commits are clean. | Completed prototype | Sprint deliverables ready |