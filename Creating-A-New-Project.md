Creating a new project in Android Studio is as simple as following their built in setup wizard. You can follow along to all of these steps using Android Studio 2.3.3 (the current stable version at the time of publication).

1. Open Android Studio and select "Start a new Android Studio project"

![Android Studio](https://i.imgur.com/Umepu4X.png)

2. Set up your new project by entering a project name (HackathonDemo), and a package name (such as yourname.com or yourcompany.com), and a location on your computer to save the project.

![Android Studio](https://i.imgur.com/xk14bQz.png)

3. Select your target SDK. This is the minimum version of Android that your project will support. In many cases, API 19 (Android 4.4 KitKat, seen below) is enough. Android Studio will tell you how many active devices can run your application, with the choice you select.

![Android Studio](https://i.imgur.com/DoYcodr.png)

4. Select your initial activity (if any). The wizard seen below allows you to select a number of typical activity types (maps, master detail flow, navigation drawer, etc) and will pre-populate your activity file with the boiler plate code necessary to complete that activity. For this example, we'll just use "Empty Activity".

![Android Studio](https://i.imgur.com/tCuYWsl.png)

5. Enter a name and layout file for your main activity. For this project, calling it "MainActivity" is enough, but you should always consider a name relevant to what will be on the screen such as "LoginActivity". For the layout name, it is convention to use the reverse of the activity name, but in snake case. "MainActivity" becomes "activity_main" and "LoginActivity" because "activity_login", for example.

![Android Studio](https://i.imgur.com/C7Z3PO9.png)

That's it! Once you hit "Finish", you should see Android Studio doing its thing to create your new project. Wait for the IDE to finish all of it's build steps, and proceed to the next lesson to set up your activity's view.

