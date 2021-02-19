# MyCargonaut
![MyCargonaut](https://imgur.com/SXr5BiR.png)

While the code base may seem a bit bloated for what it does, MyCargonaut has several interesting and new technologies working behind the scenes. The dev team is by no means experts, yet we are positive you too can find it interesting and/or informative.

We were using the following technologies:

## Backend
* JavaScript (ES6)
* [Java (openjdk15)](https://github.com/ojdkbuild/ojdkbuild)
* [Javalin (3.13)](https://github.com/tipsy/javalin)
  * a Java webframework that serves as the basis for our backend code

## Frontend
* HTML5
* [Bootstrap (5.0.0)](https://github.com/twbs/bootstrap)
* CSS3
* [JTE](https://github.com/casid/jte)
  * A Java based template rendering engine used for rendering our projects html sites. It was mostly chosen because there was a tutorial for its usage in concert with Javalin at hand. While during development it seemed fine, problems arose while attempting to deploy the project on Heroku that were partly traced back to (possibly just our usage of) JTE

## Testing
* [JUnit5](https://github.com/junit-team/junit5/)
* [Hamcrest](https://github.com/hamcrest/JavaHamcrest)
* [npm (7.5.2)](https://github.com/npm/npm)
* [Mockito](https://github.com/mockito/mockito)
* [Unirest](http://kong.github.io/unirest-java/)
* [Selenium](https://github.com/SeleniumHQ/selenium)
* [WebDriverManager](https://github.com/bonigarcia/webdrivermanager)

## CI/CD
* [TravisCI](https://travis-ci.org/)
  * serves as our CI/CD tool that creates a build for each push or pull request of this project. It is set up to automatically test the build with the test cases at hand
* [SonarCload](https://www.sonarcloud.io/)
  * an automatic code review that serves as our linter for this project, as HoundCI - the linter we used for IOKE - does not support Java based projects
