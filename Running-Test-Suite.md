# Frequently encountered issues
* Tests not running/app not starting -> Ensure phone is in USB debugging mode and run tests with debug button
* Emulator gets stuck at turning device location on -> Some APIs are not covered by my `Utility.turnOnDeviceLocation()` workaround, you will have to manually give it permission for now and let me know which API you are encountering the issue with if it still happens.

# Runs one or all tests in a file
**For creating and debugging a test**
* This will open the emulator automatically
* Press the debug button next to the test class or method
* Will automatically create a run/debug configuration specific to that file that can be re-run from the top right corner debug button
![](https://i.ibb.co/WFgVGfH/Untitled.png)


# Runs all tests without Gradle
**Make sure the tests pass here first. Use this method to check tests pass together**
* This will open the emulator automatically
* Add a new Run/Debug configuration with that looks like the image below
* Press OK, and press the DEBUG button (PLAY button might cause some issues)
![](https://i.ibb.co/stJqV74/Untitled.png)

# Runs test with Gradle and generates Jacoco Report
**Once all tests pass in from the previous method, use this method to generate the report**
* In `build.gradle` make sure `testCoverageEnabled true`
* Have the emulator/phone up and running (possible issue if not run with DEBUG button)
* do command `gradle jacocoTestReport`
* check report under `SOEN390\app\build\reports\jacoco\jacocoTestReport\html\index.html`