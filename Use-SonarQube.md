Here are the steps to setup and use SonarQube: 

1. Download sonarQube: https://www.sonarqube.org/downloads/ and extract the folder
2. Make sure that your java version is the same as the one declared in conf/wrapper.conf
3. Run the command StartSonar in folder bin\windows-x86-64
4. Go to localhost:9000 and login with login: admin and password: admin
5. Create a project with a token for identification
6. Add your token in the SOEN390 project in the file gradle.properties for variable the systemProp.sonar.login.
7. In the SOEN390 project directory, run the command: gradlew sonarqube -Dsonar.projectKey=test -Dsonar.host.url-http:localhost:9000 -Dsonar.login=YOURTOKEN
8. The report should then be generated on localhost:9000.

Note: The tutorial provided by the class is similar and quite useful.

