# Filtering
## "All" Users from Firestore
The Home Page's local state tracks users in four levels:
* _fullbucket_ - all of the users, queried from the Firestore's users collection
* _nondisplayed_ - the users we never want to display, set by checking the logged-in user for their ID and querying the Firestore for all the users they've previously challenged or matched with
* _allUsers_ - once the _fullbucket_ and _nondisplayed_ users are set in set, allUsers is set by removing the _nondisplayed_ users from the _fullbucket_
* _users_ - the users actually displayed on the page, set by applying user-set filters (see **Checkboxes** below) to the _allUsers_ list; this one updates repeatedly as the app is used

Every user document in Firestore has a _rivals_ array, which holds the IDs of all the users they've matched with, and a _pending_ array, which has the IDs of the users they've sent challenges to but haven't (yet) matched back with them. These two arrays make up the _nondisplayed_ state, which is updated once when the Home Page first loads and every time the user challenges another user (see **Matching** below), thus updating the rendered view, as the _users_ state is updated through a useEffect function that depends on the _nondisplayed_ state.

## Checkboxes
## Local States

# Matching
## Querying the Rivalries Collection