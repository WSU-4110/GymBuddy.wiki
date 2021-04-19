### Bug Repository

1. Issue: Android Studio code would not store the user credentials properly on its database on Firebase.
   Fixed: On Android Studio: Tools-->Firebase-->Authentication-->Install the plug-ins. (MAA)

2. Issue: App would often crash on the emulator whenever the it would be launched.
   Fixed: Tackled every newly added part of the code individually to check what caused the crashed and reorganized the order of xml pages. (MAA)

3. Issue: matching would only reference one user object at a time and delete the other object.
   Fixed: created a separate object for reference instead of calling it each time.

4. Issue: user preferences page crashes when loaded
   Fixed: there was an issue with the way it called to the database

5: Issue: App defaults to home screen instead of login screen

6: Issue: Messaging page crashed on click.  
   Fixed: Resolved issue with the activity page and bad linking.

7: Issue: Any Android code pulled from an "android" branch refused to run.    
Cause: Bad merger.     
Soln: We have relocated all android studio code to the "sprint4" branch and have re-label the android branch to include a warning.

8: Issue: Android studio refused to run on on some desktops. Emulator also refused to run.    
Cause: Unknown.   
Soln: Ragib and Kevin have both used second computers and are now able to work in the IDE.

9: Issue: Code pulled from sprint4 was missing the android manifest file and as a result would not run.    
Cause: Bad merger on sprint4 branch.   
Soln: Used git revert to roll back the commits and ensured a proper merger of the code.

10: Issue: user can be matched with themselves



