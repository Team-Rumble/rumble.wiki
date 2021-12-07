# RIVALS | INTERESTS | SETTINGS

## RIVALS

**Rivals component's ** purpose is to display the a _list rivals a_ **User** has as accepted rivals.

**First**, _we'll need to get the current User's reference information by using:_

                 const user = auth.currentUser;
                 const [rivalsID, setRivalsID] = useState([])
                 const [rivals, setRivals] = useState<Array<object>>([]);

**Second,** _we'll need to set a local state with the list of the **User rival's IDs** by creating an async function **rivalsList()** that will get us that data from the User:_

                   async function rivalsList(){
                     const userRef = doc(db, "users", user!.uid);
                     const userSnap = await getDoc(userRef);
                     setRivalsID(userSnap.data()!.rivals)
                   }
This function is being invoke in a _useEffect()_ that only runs if the **rivalsID** is empty. 

                      useEffect(() => {
                        if(!rivalsID.length) rivalsList()
                      }, [rivalsID])

Third, once the state has been set with a list of rival's UIDs (User ID authomatically populated by Firebase Authentication at [SignUp](https://github.com/you-wanna-pc-of-me/rumble/wiki#:~:text=Firebase%20Authentication)
