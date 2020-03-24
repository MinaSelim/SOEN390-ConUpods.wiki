# Runs all tests without Gradle
* Add a new Run/Debug configuration with that looks like the image below
* Press OK, and press the DEBUG button (PLAY button might cause some issues)
![](https://i.ibb.co/stJqV74/Untitled.png)

# Runs test with Gradle and generates Jacoco Report
* In `build.gradle` make sure `testCoverageEnabled true`
* Have the emulator/phone up and running (possible issue if not run with DEBUG button)
* do `gradle jacocoTestReport`
* check report under `SOEN390\app\build\reports\jacoco\jacocoTestReport\html\index.html`