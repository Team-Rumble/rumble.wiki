## Setting Up Authentication in Sign Up/Sign In Screens

For User validation, the team decided to use Authentication from Firebase to authenticate the users using email and password.

* Creating a User on SignUpScreen.tsx by using {auth} from our firebase file.
  * By creating a handleSignUp function, this will take {auth} and its built in method called "createUserWithEmailAndPassword()" that will take the email and password as parameters that have been stored in state. This will create a user with the given email and password.
  * Once the user has been created, a "user" variable will be declare with the userCredentials.user.
  * To link this user created in authentication with Firestore, the team utilize {doc, setDoc} from firestore as follow:
  _await setDoc(doc(db, "users", user.uid), {email: email, password: password});_