If you're having trouble signing in with Google, your `SHA1` fingerprint in your Android emulator may not have access to the Firebase project.

Here are the steps to resolve this issue:
* Open the project in Android Studio
* Click on the **Gradle** tab on the right side
* Type `gradle signingReport` or find it in the `task` dropdown, if you are unable to find this task/dropdown follow this [link](https://stackoverflow.com/questions/67405791/gradle-tasks-are-not-showing-in-the-gradle-tool-window-in-android-studio-4-2)
* Run this task by pressing enter or double clicking it
* The task should generate a `SHA1` key in your terminal window, **copy** this!
* Go to the firebase console, click the gear icon on the left side, and go to **Project Settings**
* Under the **general** tab, scroll down to to the **SDK setup and configuration** panel
* Click `Add fingerprint` and paste your `SHA1` key here
* Try logging in with Google, it should be working now!