Here we will address some common problems that teams can encounter when working with Android Studio. This is not intended to be even close to an exhaustive list, but merely to serve as a starting point when a team does not know what else to do.
<br><br>
## Project will not compile
The project looks fine, but when you compile the code (or build the project/try to run it on the computer) any sort of error message is returned. There are many reasons for this, a few of which are outlined below. 

### **Android Studio says that the version of Android is wrong or some files are missing.**
This can happen for several reasons:
* Android Studio for whatever reason is not using the proper version of Android.
    1. Re-install the Android SDK and ensure that it is one of the versions for FTC (19-23)
    2. Ensure that Java is installed, version 7 or higher, though version 8 is recommended
    3. Once both of these have been installed, open the Android Studio Project and ensure that the project has been configured to use the proper version of Android. 
        1. Go to Project Structure (CTRL+ALT+SHIFT+S or see the image below)
<br>
            ![Project Structure](https://raw.githubusercontent.com/adwiii/FTC-731/5262c15b87f927306e0c3d0d2f162dedc271f9bc/WikiDocs/Android%20Studio%20Help/Project%20Structure.png)
        2. At the screen displayed, under the 'Compile SdK Version' drop down menu, ensure that the API version that you installed in above is selected and hit apply. (See image below)
<br>
            ![Project Structure Popup](https://raw.githubusercontent.com/adwiii/FTC-731/5262c15b87f927306e0c3d0d2f162dedc271f9bc/WikiDocs/Android%20Studio%20Help/Project%20Structure%20Popup.png)
            - Some teams will find that a Java API version (1.7 or 1.8) will appear in this drop down as well, or even be selected by default. This will not work, and will cause the errors mentioned above. This is sometimes confusing, as much of the Java code used in the project will compile properly; however, any code that uses Android libraries will display errors. This can cause the error to be hidden to the team if the code they are editing does not generate these errors.
<br><br>
* The project is missing some of the *FTC* files.
   1. In this case, it is simplest to proceed with the directions below in recreating the project.

    

If all of these methods fail, sometimes the easiest way to fix the issue is to 'start over' with the Android Studio project. There are necessary files that Android Studio generates automatically when you create the project, and often recreating the project, even if it contains the same code, will fix the issue. See the last section of this page for information on how to 'start over' by recreating the project.