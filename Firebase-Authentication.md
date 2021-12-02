# Setting Up Authentication in Sign Up/Sign In Screens

For User registration, login, and sign out, the team decided to use Authentication from Firebase to authenticate the users using email and password.

## Setting up Sign Up:
* Creating a **User** on **SignUpScreen.tsx** by using **{auth}** from our firebase file.
  * By creating an _async handleSignUp function_, it will use **{auth}** and its built in method called **"createUserWithEmailAndPassword()"** that will take the email and password as parameters that have been stored in state. This will create a user with the given email and password.
  * Once the user has been created, a "user" variable will be declare with the userCredentials.user.
  * To link this user created in authentication with Firestore, the team utilize **{doc, setDoc}** from firestore as follow:

          _await setDoc(doc(db, "users", user.uid), {email: email, password: password});_

  This means that we are awaiting for a new document to be inserted into the "users" collection, passing the "user.uid" as the document name and the information to be the email and password passed as an object.

* Once User has signed up, the useEffect will check for the user with **_auth.onAuthStateChanged()_** to validate that if user has been authenticated, then will navigate to the given screen, which in this case is _"HomePage"_.

## Setting Up Sign In:
