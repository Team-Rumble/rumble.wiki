# Filtering
## "All" Users from Firestore
The Home Page's local state tracks users in four levels:
* fullbucket - all of the users, queried from the Firestore's users collection
* nondisplayed - the users we never want to display, set by checking the logged-in user for their ID and querying the Firestore for all the users they've previously challenged or matched with
* allUsers - once the fullbucket and nondisplayed users are set in set, allUsers is set by removing the nondisplayed users from the fullbucket
* users - the users actually displayed on the page, set by applying user-set filters (see below) to the allUsers list


## Checkboxes
## Local States

# Matching
## Querying the Rivalries Collection