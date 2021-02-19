# Testing & Deployment

![MyCargonaut](https://imgur.com/SXr5BiR.png)

## Testing

Our testing was admittedly not as thorough it could have been. Yet we covered all types of testing within MyCargonaut:

From Unit-Tests via JUnit5, from Integration tests with Unirest from E2E and UI tests with Selenium and WebDriverManager.

Test classes can be found in [app/src/test/java/my_cargonaut](https://github.com/LucasF-42/my-cargonaut-v2/tree/master/app/src/test/java/my_cargonaut).  

Unit-Tests are organized in the same structure as the `main`-package where a single test class is used for testing its corresponding class in `main`, the class names are essentially the same as well, with testing classes having a simple "Test" appended to their name.  

Functional/Integration-Tests can be found in [FunctionalTest.java](https://github.com/LucasF-42/my-cargonaut-v2/blob/master/app/src/test/java/my_cargonaut/FunctionalTest.java) and are blackbox tests, testing the running server for expected responses on a given request.

E2E-Tests can be found in [EndToEndTest.java](https://github.com/LucasF-42/my-cargonaut-v2/blob/master/app/src/test/java/my_cargonaut/EndToEndTest.java). They use a headless browser to test interactions and use cases a user would have while using MyCargonaut.

Our strategy was to be able to show that we have understood all types of testing and could have increased the coverage if we had just more time for thorough testing.

## CI/CD

Travis CI is being used for CI/CD. On top of running the test cases with each build, it is also configured to run 'Sonarqube', an automatic code review tool.

### Travis CI

Travis CI automatically assembles the project during each build (Triggered by a Pull-Request or a Push on Git) and runs the test cases that have been implemented, failing the build if any test was not passed.  
Afterwards, an analysis by Sonarqube is being conducted, that also fails the build, if it does not passed the "Quality Gate" that has been defined for this project in Sonarqube.

### Sonarqube

Sonarqube is an automatic code review tool that runs its analysis as part of the Travis CI-build process. It detects bugs, code smells, possible security issues and displays information like current code coverage.
The Sonarqube-Dashboard for this MyCargonaut is available [here](https://sonarcloud.io/dashboard?id=LucasF-42_my-cargonaut-v2).
(Admittedly, our code does have a lot of code smells and a few bugs, but from the point we added Sonarqube to our project, there was not enough time to tend to those problems).

## Deployment

We were unable to get a __continous__ deployment to work for MyCargonaut.  
First and foremost, there were issues with necessary precompilation of JTE-templates (used for rendering our applications pages) in combination with Gradle, our projects build tool. While there is a plugin to set up this precompilation, it was only available for Maven (at the time of writing). But even then it needed further refinements and did not work "out of the box". Apart from that, it seemed difficult for us to enable our server to store the serialized data used for persistency on Heroku, as it'd require us to get an AWS-S3 storage system which we deemed out of the question, given the time constraints we were facing at that point.

What we've been able to do though, is creating an "offshoot-branch" ([herokuDeploy](https://github.com/LucasF-42/my-cargonaut-v2/tree/herokuDeploy)) that diverges slightly in terms of project structure and codebase, as well as using Maven as a build system. Only for this branch we were able to configure Travis CI to __automatically__ deploy to 'Heroku' (successfully) on each build. This version of MyCargonaut can be found [here](https://kms-mycargonaut.herokuapp.com) - beware that it may take a few moments to start up, though.