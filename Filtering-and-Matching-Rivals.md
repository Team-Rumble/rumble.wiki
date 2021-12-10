# Filtering
## "All" Users from Firestore
The Home Page's local state tracks users in four levels:
* _fullbucket_ - all of the users, queried from the Firestore's users collection
* _nondisplayed_ - the users we never want to display, set by checking the logged-in user for their ID and querying the Firestore for all the users they've previously challenged or matched with
* _allUsers_ - once the _fullbucket_ and _nondisplayed_ users are set in set, allUsers is set by removing the _nondisplayed_ users from the _fullbucket_
* _users_ - the users actually displayed on the page, set by applying user-set filters (see **Checkboxes** below) to the _allUsers_ list; this one updates repeatedly as the app is used

Every user document in Firestore has a _rivals_ array, which holds the IDs of all the users they've matched with, and a _pending_ array, which has the IDs of the users they've sent challenges to but haven't (yet) matched back with them. These two arrays make up the _nondisplayed_ state, which is updated once when the Home Page first loads and every time the user challenges another user (see **Matching** below), thus updating the rendered view, as the _users_ state is updated through a useEffect function that depends on the _nondisplayed_ state.

Additionally, we have a listener on the User collection so when it updates (i.e. a new user signs up), the Home Page will rerender to include that new user in its display.

## Checkboxes
React-Native lacks a built-in checkbox input component, so our checkboxes are two icons (one checked and one unchecked) that depend on local state to determine which icon to render. Each interest checkbox is passed a state setter function which flips that interest's status in state from true to false, or vice versa. Every time the _art_ checkbox is clicked, the _art_ state of the Home Page component is toggled, and so on.

When the user exits out of the filtering menu, these interest booleans in state are applied and the _users_ list in state is filtered to only show users whose interests match the selected filters. It's important to note that these filters work as logical ORs rather than ANDs. If I filter for users by _cooking_ and _math_, I will see users who have either of these interests listed; it's not necessary for them to have both.

# Matching
When a user challenges another user, there is a possibility that the second user has already challenged the first - which would make them a match - or not.
## Querying the Rivalries Collection
When a user challenges another, first Firebase runs a query to the rivalries collection in Firestore to see if there's already a document between those users. As Firestore is a non-relational database, our rivalries collection is a manually created junction table; when documents are added, they are created with a unique ID following the format of _challengingUserID_otherUserID_. So when a user challenges someone, if they've already been challenged by that user, their rivalry document's ID will be the other user's ID first then theirs, and we query by that ID format.
## Creating a Challenge
If there isn't a pre-existing document, it means the logged-in user is challenging the other but not creating a match. As previously mentioned, this document's ID has the format of _challengingUserID_otherUserID_ and sets the challengingUser as _userOneID_ with _userOneMatch_ set to true. The other user is set as _userTwoID_ with _userTwoMatch_ set to false. A second query to the Firestore finds the challenging user's document and adds the other user's ID to their _pending_ list, as well as updating the _nondisplayed_ state to include this user, thus updating the view.
## Matching a Rivalry
If there is a pre-existing document, that means the two users have now matched. The document gets updated so that the _userTwoMatch_ field is now set to true, and an overall _active_ field on the rivalry document it set to true as well. Queries are then made to the logged-in user's document to add the other user to their _rivals_ list, and to the original challenger's document to move the logged-in user from their _pending_ list to their _rivals_ list. As above, the newly matched user is now updated to the _nondisplayed_ state to update the view.