# Filtering
## "All" Users from Firestore
When the Home Page, which displays to the user a list of other users to potentially match with, mounts, it queries the Firestore's users collection with a useEffect function. Then it checks the logged in user for their ID, removes them from the list of all users, and sets the remaining users to the _allUsers_ state in local state.

## Checkboxes
## Local States

# Matching
## Querying the Rivalries Collection