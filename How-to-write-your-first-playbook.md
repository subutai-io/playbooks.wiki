## Repository
At that moment we have separate repository for playbooks for SS: https://github.com/subutai-io/playbooks/

This repository contains sources required for executing Serenity tests.

## Selenium and Serenity
We are using **Serenity** BDD library in out automated acceptance tests. You can find more details about it [here](http://www.thucydides.info/#/whatisserenity).

Serenity use **Selenium** as well-known library for automated web tests. In current state all our tests is web-based, so all of them uses Selenium. 

## Repository structure
1) Root level of the [repository](https://github.com/subutai-io/playbooks/) contains POM-file and scripts required for running test in different cases:

![image](https://cloud.githubusercontent.com/assets/8612618/19425957/74bb6318-945a-11e6-8299-420b0457334c.png)
  

2) Directory [src/test/resources](https://github.com/subutai-io/playbooks/tree/master/src/test/resources) contains files, options, browser profile required for tests and stories itself: 

![image](https://cloud.githubusercontent.com/assets/8612618/19425914/171bf664-945a-11e6-9881-f23a539dfb41.png)


3) Directory [src/test/java](https://github.com/subutai-io/playbooks/tree/master/src/test/java/od) contains sources of the tests steps, web-pages and additional classes: 

![image](https://cloud.githubusercontent.com/assets/8612618/19425813/01405ec6-9459-11e6-881b-135b87504cbd.png)

### Story files
Story files uses human-readable text for describing what is going on during tests and expected results. 

Story files contains scenario, one or several. Each scenario should be simple task with well defined steps and results. 

You can find example of such scenario [here](https://github.com/subutai-io/playbooks/tree/master/src/test/resources/stories/general_playbooks)

![image](https://cloud.githubusercontent.com/assets/8612618/19426221/9cce6fec-945c-11e6-99ee-60c113d23111.png)

Story files uses Given/When/Then patterns for implementing steps. 

### Given/When/Then
Given/When/Then is commonly used system for describing cases:
* **Given** - describes a state of the system the should be used as base for future steps.

* **When** - describes an action that an user should perform to get required results. 

* **Then** - describes a state of the system that user should observe after previous action to validate results. 

Each Given/When/Then line should have own JBehave implementation written in Java with required classes and methods. 

Current implementation provides us following source files for describing steps: 

![image](https://cloud.githubusercontent.com/assets/8612618/19426553/5a54e148-945f-11e6-8c63-ef0046959160.png)

And it contains ordinary Java code with special notation to bind it Story file line:

![image](https://cloud.githubusercontent.com/assets/8612618/19426600/a2bb1f10-945f-11e6-977f-7ce164e80ab5.png)

Steps described in [test/java/od/steps/serenity/SubutaiSteps.java](https://github.com/subutai-io/playbooks/blob/master/src/test/java/od/steps/serenity/SubutaiSteps.java) file implement behavior on web-pages using Selenium methods, like `type`, `click`, `containsText` etc: 

![image](https://cloud.githubusercontent.com/assets/8612618/19426745/f6cc6b76-9460-11e6-8b60-df7942ad6280.png)


## Web-pages 
All objects that used for interacting with web-pages should be described using special files:

![image](https://cloud.githubusercontent.com/assets/8612618/19426829/8a2beb30-9461-11e6-9b64-02bc94c58375.png)

Commonly it uses `XPath` description for locating web-elements:

![image](https://cloud.githubusercontent.com/assets/8612618/19426889/ec36a31a-9461-11e6-8bbb-83db1200069a.png)

After describing web-page elements you can start using it calling required methods.

## Firefox version

Unfortunately latest versions of Mozilla Firefox does not supported by Selenium tests. 

We have to use Firefox with version 45 for current test. 

It should be fixed in future version.

## Running tests

## Getting results of tests

## Automation 