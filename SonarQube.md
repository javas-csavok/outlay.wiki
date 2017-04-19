# Enabling SonarQube static code analysis on the project
I added the sonar-project.properties to the outlay directory and updated the .travis.yml file, to run the code analysis after every Travis-CI build. We commented out some parts of the .travis.yml so the build won't take up so much time. At first the project had some vulnerability- and reliability issues, but we fixed it easily, though there are still many code smells to look out for. The project is currently A graded in all possible ways except for code-coverage, which is because we didn't manually write tests for the 5 new lines, because it's not a part of the task.

The SonarQube link to the project:
https://sonarqube.com/dashboard?id=a1b2c3