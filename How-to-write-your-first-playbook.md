# How To Write Your First Playbook

## Repository
At that moment we have separate repository for playbooks for SS: https://github.com/subutai-io/playbooks/

This repository contains sources required for executing Serenity tests.

## Selenium and Serenity
We are using **Serenity** BDD library in our automated acceptance tests. You can find more details about Serenity [here](http://www.thucydides.info/#/whatisserenity).

Serenity uses well-known **Selenium** as library for automated web tests. In our current state all tests are web-based, so all of them use Selenium. 

## Repository Structure
1) The root level of the [repository](https://github.com/subutai-io/playbooks/) contains a Maven POM-file and scripts required for running tests in different cases:

![image](https://cloud.githubusercontent.com/assets/8612618/19425957/74bb6318-945a-11e6-8299-420b0457334c.png)
  

2) The directory [src/test/resources](https://github.com/subutai-io/playbooks/tree/master/src/test/resources) contains files, options, and the browser profile required for tests and stories itself: 

![image](https://cloud.githubusercontent.com/assets/8612618/19425914/171bf664-945a-11e6-9881-f23a539dfb41.png)


3) The directory [src/test/java](https://github.com/subutai-io/playbooks/tree/master/src/test/java/od) contains sources of the test steps, web-pages and additional classes: 

![image](https://cloud.githubusercontent.com/assets/8612618/19425813/01405ec6-9459-11e6-881b-135b87504cbd.png)

### Story Files
Story files use human-readable text to describe what is going on during tests and the expected results. 

Story files contain one or more scenarios. Each scenario should be a simple task with well defined steps and results. 

An example of such a scenario can be found [here](https://github.com/subutai-io/playbooks/tree/master/src/test/resources/stories/general_playbooks):

![image](https://cloud.githubusercontent.com/assets/8612618/19426221/9cce6fec-945c-11e6-99ee-60c113d23111.png)

Story files use Given/When/Then patterns to implement steps. 

In addition to Given/When/Then there is one other action you may need during test development. {And} pattern, just use action from previous line, to simplify reading. 

Here is the detailed Serenity BDD guide: http://www.thucydides.info/docs/serenity/. You can use first parts of it to get familiar with BDD. 

### Given/When/Then
Given/When/Then is commonly used system for describing cases:
* **Given** - describes a state of the system that should be used as base for future steps.

* **When** - describes an action that a user should perform to get required results. 

* **Then** - describes a state of the system that user should observe to validate results after previous action. 

Each Given/When/Then line should have its own JBehave implementation written in Java with its required classes and methods. 

The current implementation provides us the following source files for describing steps: 

![image](https://cloud.githubusercontent.com/assets/8612618/19426553/5a54e148-945f-11e6-8c63-ef0046959160.png)

And it contains ordinary Java code with a special notation to bind it to a Story file line:

![image](https://cloud.githubusercontent.com/assets/8612618/19426600/a2bb1f10-945f-11e6-977f-7ce164e80ab5.png)

Steps described in [test/java/od/steps/serenity/SubutaiSteps.java](https://github.com/subutai-io/playbooks/blob/master/src/test/java/od/steps/serenity/SubutaiSteps.java) file implement behavior on web-pages using Selenium methods, like `type`, `click`, `containsText` etc: 

![image](https://cloud.githubusercontent.com/assets/8612618/19426745/f6cc6b76-9460-11e6-8b60-df7942ad6280.png)


## Web-pages 
All objects used to interact with web-pages should be described using special files:

![image](https://cloud.githubusercontent.com/assets/8612618/19426829/8a2beb30-9461-11e6-9b64-02bc94c58375.png)

It's common to use `XPath` locators to reference web-elements:

![image](https://cloud.githubusercontent.com/assets/8612618/19426889/ec36a31a-9461-11e6-8bbb-83db1200069a.png)

After referencing a web-page element you can start using it with required methods.

<!--
PARENT_PATH: /
ORIGIN: github
-->
