## Firebase Function Definitions

* **createUserWithEmailAndPassword():**
Creates a new user account associated with the specified email address and password. On successful creation of the user account, this user will also be signed in to your application. User account creation can fail if the account already exists or the password is invalid.

* **signInWithEmailAndPassword():**
Asynchronously signs in using an email and password. Fails with an error if the email address and password do not match.

* **onAuthStateChanged():**
Adds an observer for changes to the user's sign-in state.

* **signOut():**
Signs out the current user.