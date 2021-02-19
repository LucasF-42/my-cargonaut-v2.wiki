# Testing & Deployment

![MyCargonaut](https://imgur.com/SXr5BiR.png)

## Testing

Our testing was admittedly not as thorough it could have been. Yet we covered all types of testing within MyCargonaut:

From Unit-Tests via JUnit5, from Integration tests with Unirest from E2E and UI tests with Selenium and WebDriverManager.

Our strategy was to be able to show that we have understood all types of testing and could have increased the coverage if we had just more time for thorough testing.

TRAVIS CI is being used for CI/CD. On top of running the test cases with each build, it is also configured to run 'Sonarqube', an automatic code review tool.

## Deployment

Because of issues regarding precompiling JTE-templates using Gradle, our build-tool, among others we were unable to get a continouos deployment to work for this project.  

What we've been able to do is creating an "offshoot-branch" ('herokuDeploy') that diverges slightly in terms of project structure and codebase, as well as using Maven as a build system. Only for this branch we were able to configure TRAVIS CI to automatically deploy to 'Heroku' (successfully) on each build. This version of MyCargonaut can be found [here](https://kms-mycargonaut.herokuapp.com) - beware that it may take a few moments to start up, though.