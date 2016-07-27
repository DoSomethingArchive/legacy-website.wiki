# The Tool

Before any deploy, we want to make sure that all the code is working as expected, especially for experiences core to the Do Something experience (creating an account, signing up for a campaign, reporting back, etc.). To do this, we use Ghost 👻  Inspector, a tool that runs customizable, automated tests and test suites on our site, mimicking the actions of a user and checking for expected behavior.

You can create an account at [https://ghostinspector.com/](https://ghostinspector.com/) and ask an existing administrator to invite you to the DoSomething.org organization within the tool.

# The Old Days

Before using this tool, this set of tests was performed manually by a member of the product team, using [this guide](https://docs.google.com/document/d/1f70BbopNYGigkoOasHaWSmX5_8LrFcwHBWR4rzA-6JA/edit) (current as of January 2016). If you take a peek 👀, you can see the kinds of things we would look for while testing -- everything from functionality to aesthetic to transactional emails.

# The Thor Suite

[This suite](https://app.ghostinspector.com/suites/56980f16812f6dd51bc172f2) tests all the core experiences on the Do Something site:

* Static Content (11 Facts page, Our Team page)
* Logging in and going to your profile as an existing user
* Homepage (Campaign Finder, Tiles)
* Signing up for a closed campaign
* Signing up for a campaign via an alpha permalink
* Signing up for an SMS campaign
* Signing up for a campaign
* Kudos Functionality
* Header Navigation
* Forgot Password Flow
* Internal Search
* Action Page Social Shares
* Account Creation
* Submitting a Help Ticket
* Reporting Back

It runs every time Thor is deployed as part of the Jenkins job, and reports results both in the 👻 Inspector UI and into the Ghost Inspector channel in Slack. In addition to the test suite passing, 4 transactional emails must be sent to the Ghost Inspector channel, a test ZenDesk ticket has to appear in the channel, and a text must be received. The full checklist can be viewed [here](https://github.com/DoSomething/phoenix/wiki/Deployment-Process).

As new features get added to the site, new tests should be written to test that functionality.

# The Production Suite

There are a set of tests that test behavior on production, found [here](https://app.ghostinspector.com/suites/565c775f3248e5e72835194d). Daily, the suite tests the donate flow, and hourly tests that the homepage loads and internal search works.

# Quirks + Not Quirky Facts

* Because we wanted to be able to see the results 
* Thor refresh -- optimizely, chansgesi n the Drupal config, campaigns close, SMS campaign, transactionals
* 👻 Inspector has the ability to compare how the screenshot of the test compares to how the screen looks when the test is being run now. Most tests in the Thor suite do not compare screenshots, simply because they increase the likelihood that something will error without adding value.
* To make the 
* In order to run certain tests, you need to create a new user each time. To do so, a dummy email address was created testrecipient@dosomething.org. To generate a new user each time, we added a timestamp token to the email. The email that is input into the test is: testrecipient+{{TIMESTAMP}}@dosomething.org.
* To test the account of an existing user, we use testrecipient@dosomething.org. The password for this email can be found in [step 10](https://app.ghostinspector.com/tests/56b0d628ccad33947d24cfd7/steps#10).
* ZenDesk (our member support software), 
