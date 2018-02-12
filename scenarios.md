write the scenarios 

Feature: open the browser and open gmail
  Scenario: open the browser and open gmail for a specific user
    Given a browser
    when I type "gmail.com"
    then the account page should be displayed

  Scenario: Sign up a new user
    Given the user is on landing page
    When she chooses to sign up
    And she provides the first name as Sukesh
    And she provides the last name as Kumar
    And she provides the email as validemail@aq.com
    And she provides the password as password
    And she provides the confirm password again as password
    And she signs-up
    Then she should be logged in to the application 





Also now is the time to familiarize yourself with some cucumber terminologies. If you see the feature file content, you can notice the following keyword:
Feature: Cucumber mandates to write a brief feature description of the scenarios you want to write in a feature file.
Scenario: Before writing any scenario it also mandates the user to write a brief scenario description.
Given/When/Then/And - Every step in your scenario would be starting with one of them.
There are more such keywords but let's talk about them as they get introduced later in the 