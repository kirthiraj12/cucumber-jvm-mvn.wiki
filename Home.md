Welcome to the cucumber-jvm-mvn wiki!



http://www.seleniumframework.com/cucumber-jvm-3/cucumber-jvm-and-selenium/


Java world is too big and there are so many solutions, libraries and Test Automation solutions. Anyways, to whittle it down to our discussion on the web automation side, some of the tools that work well hand in hand with a Java based solution are Selenium, TestNG, Apache POI, jax and jars that can be plugged in any time.

Hence cucumber was NOT that popular in Java world. But does that mean we did not have a way to execute Java via cucumber at all . Nopes ! We already talked about it extensively how Java and Ruby worlds can co-exist and how we can use Java libraries with our Ruby code.


step 1: check the java version 

25007-mbpr:~ karlin.kappala$ java -version
java version "1.8.0_101"
Java(TM) SE Runtime Environment (build 1.8.0_101-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)

Step2: download maven binary zip from here http://maven.apache.org/download.cgi

step 3: create a empty git hub project and open it in git desktop

step 4: install IntelliJ and import the project, add maven while import and JDK and complete

Step 5: go to preferences, plugin and search for cucumber for java and install 

restart IntelliJ 

Step 6: add the following decencies to get started 

   <dependencies>
    <dependency>
        <groupId>info.cukes</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>1.2.4</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>info.cukes</groupId>
        <artifactId>cucumber-junit</artifactId>
        <version>1.2.4</version>
    </dependency>
    </dependencies>

once added click on auto add that will add the libraries 


