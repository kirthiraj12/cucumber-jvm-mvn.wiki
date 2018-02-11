Using java , IntelliJ 


Cucumber-jvm for writing test scenarios
JUnit for doing assertions etc


So basically, our framework is dependent on a bunch of smaller projects or jar's in our case. This is where a dependency management tool comes into picture.+

We could have chosen to download and add all the required jars into some lib folder but that can easily get confusing. This is where a tool like maven can be of great help. It can pull all the dependent jars needed for our project on it's own and we wouldn't need to download and add them separately.
Also, Maven doubles up as a build tool and allows you to run tests from command line. This is of great help when we plan to integrate our test to a continuous integration process.


Download And Install

Download and install the following:
Intellij Community Edition - this is the IDE that we will use to write our feature files and all the code behind.
JAVA - Get the latest jdk on your machine. At the time of writing this book, jdk 1.8 is the latest.
Selenium - Download the selenium-java jar. We will be using selenium api's to drive the browser actions.
Maven - Download the latest maven jar. We will use it for dependency management and at a later point to demonstrate running the test through command line.