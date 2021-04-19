### Bug Repository

1. Issue: Android Studio code would not store the user credentials properly on its database on Firebase.
   Fixed: On Android Studio: Tools-->Firebase-->Authentication-->Install the plug-ins. (MAA)

2. Issue: App would often crash on the emulator whenever the it would be launched.
   Fixed: Tackled every newly added part of the code individually to check what caused the crashed and reorganized the order of xml pages. (MAA)

3. Issue: matching would only reference one user object at a time and delete the other object.
   Fixed: created a separate object for reference instead of calling it each time.

4. Issue: user preferences page crashes when loaded

5: Issue: App defaults to home screen instead of login screen

