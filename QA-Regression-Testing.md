# Regression Test

In this page:
* [What is Regression Testing?](#What-is-Regression-Testing)
* [When To Do a Regression Test](#When-To-Do-a-Regression-Test)
* [How To Do a Regression Test](#How-To-Do-a-Regression-Test)
* [Selecting-test-cases-for-regression-testing](#Selecting-test-cases-for-regression-testing)
---


## What is Regression Testing?
* Confirms that a recent program or code change has not adversely affected existing features.
* Full or partial selection of already executed test cases which are re-executed to ensure existing functionalities work fine.



## When To Do a Regression Test
* Days or Weeks before scheduled release
* Change in requirements and code is modified according to the requirement
* New feature is added to the software
* Defect fixing
* Performance issue fix 



## How To Do a Regression Test
* **Retest All**
   * All the tests in the existing test bucket or suite should be re-executed. This is very expensive as it requires huge time and resources.
* **Regression Test Selection**
   * Instead of re-executing the entire test suite, it is better to select part of the test suite to be run, they can be categorized as:
      * **Re-usable Test Cases** - can be used in succeeding regression cycles.
      * **Obsolete Test Cases** - can't be used in succeeding cycles.
* **Prioritization of Test Cases**
   * Prioritize the test cases depending on business impact, critical & frequently used functionalities. Selection of test cases based on priority will greatly reduce the regression test suite.



## Selecting test cases for regression testing
* Test cases which have frequent defects
* Functionalities which are more visible to the users
* Test cases which verify core features of the product
* Test cases of Functionalities which has undergone more and recent changes
* All Integration Test Cases
* All Complex Test Cases
* Boundary value test cases
* A sample of Successful test cases
* A sample of Failure test cases



---


Source:

* Regression Test - [What is Regression Testing? Definition, Test Cases (Example)](https://www.guru99.com/regression-testing.html)
