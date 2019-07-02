Once you have [generated your mini2Dx project](https://github.com/mini2Dx/mini2Dx/wiki/Setting-up-your-project) you're ready to import it into Apache NetBeans.

## Setting up Apache NetBeans

You need to install the following for mini2Dx development.

* [Java Development Kit 8](https://adoptopenjdk.net/)
* [Android SDK](http://developer.android.com/sdk/installing/index.html?pkg=tools) (If developing for Android, currently untested)
* [Apache NetBeans](https://netbeans.apache.org/download/nb110/nb110.html)

If developing for iOS, you'll also need the following (Untested).

* Mac OS X (iOS Development is only possible on Mac)
* The latest XCode installed (available for free on the Mac App Store)
* [RoboVM](http://robovm.mobidevelop.com/)

## Importing your project

* Go to ```File -> Open Project```
* Navigate to your project folder and select the project (From here, it is also easiest to click the drop down menu and select all of the sub projects such as `core` and `desktop` etc...)
* Press ```Open Project```. 
* First time may take a few moments to download libs and set up gradle.

## Common Problems

The projects may show as having errors, this could be due to not having downloaded the dependencies yet. Running the launchDesktop gradle task should fix this.

If you run into problems with missing artifacts, you need to delete your .m2 folder in the appropriate location:
* Windows: C:\Users\username\.m2
* Mac OS X: /Users/username/.m2
* Linux: /home/username/.m2

If you encounter a ```Unsupported major.minor version``` error, you have an incorrect version of Java installed. Please ensure you have Java 8 installed.

Javadocs don't get downloaded by default. To get Javadocs, right click on the `Configurations` folder in the project you wish to download Javadocs for and select ```Download Javadoc```

## Running your project

**Desktop**

* In the Project tab click the project to run (such as ```desktop```).
* In the Navigator tab (usually under the project window) double click the ```launchDesktop``` gradle task.

You have now created a run configuration for your desktop project. You can now select the configuration and run it.

**Android**
` Todo: Needs contributor`

**iOS**
` Todo: Needs contributor`

## Releasing your project

It's best to release your project from the command line.

* [Windows and Linux](https://github.com/mini2Dx/mini2Dx/wiki/Releasing-your-game-on-Windows-and-Linux)
* [Mac OS X](https://github.com/mini2Dx/mini2Dx/wiki/Releasing-your-game-on-Mac-OS-X)
* [Android and iOS](https://github.com/mini2Dx/mini2Dx/wiki/Releasing-your-game-on-Android-and-iOS)