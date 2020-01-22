In this page:
* [Functional Testing](#Functional-Testing)
* [Non-Functional Testing](#Functional-Testing)
* [Difference Between Functional and Non Functional Testing](#Difference-Between-Functional-and-Non-Functional-Testing)
* [Examples of Functional Testing](#Examples-of-Functional-Testing)
* [Examples of Non-Functional Testing](#Examples-of-Non-Functional-Testing)

---
See also : 
* [White Box and Black Box Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-White-Box-and-Black-Box-Testing)
* [Usability Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Usability-Testing)
---

## Functional Testing
* A type of testing which verifies that each **function** of the software operates in conformance with the requirements specification.
* It is not concerned about the source code of the application.
* Every functionality in the system is tested by:
     * Providing appropriate input;
     * Verifying the output; and
     * Comparing the actual results with the expected Results.
---


## Non-Functional Testing
* A type of testing used to check the non-functional aspects of a software like performance, usability and reliability. 
* Not explicitly designed to test the readiness the of a system
* Equally important as functional testing and affects client satisfaction
---


## Difference Between Functional and Non-Functional Testing

|  Parameters       | Functional                              | Non-Functional                         |
| ----------------- | :-------------------------------------: | :------------------------------------: |
| Execution         | Performed before non-functional testing | Performed after the functional testing | 
| Focus area        | Based on customer's requirements        | Focuses on customer's expectation.     |
| Requirement       | Easy to define functional requirements  | Difficult to define the requirements   |
| Usage             | Helps to validate app's behavior        | Helps to validate app's performance    | 
| Objective         | Carried out to validate app's actions   | Done to validate app's performance     | 
| Requirements      | Carried out using functional specs      | Carried out by performance specs       | 
| Manual Testing    | Easy to execute                         | Hard to perform                        | 
| Functionality     | Describes what the product does         | Describes how the product works        | 
| Example Test Case | Check login functionality               | Dashboard should load in 2 seconds     | 
---


## Examples of Functional Testing
- **Unit Testing**
  - Testing of individual software component  or module.
  - Typically done by programmer as it requires detailed knowledge of the internal program design and code.
  - May also require developing test driver modules or test harnesses.

- **Integration Testing**
  - Testing of all integrated modules to verify the combined functionality after integration.
  - Modules are typically code modules, individual applications, client and server applications on a network, etc.
  - Especially relevant to client/server and distributed systems.

- **System Testing**
  - Type of testing where the entire system is tested as per the requirements.
  - Black-box type of testing that is based on overall requirement specification and covers all the combined parts of a system.

- **Sanity Testing**
  - Done to determine if a new software version is performing well enough to accept it for a major testing effort or not.
    - i.e. If an application is crashing for the initial use then the system is not stable enough for further testing.

- **Smoke Testing**
  - This type of testing is done by the testing team whenever a new build is provided by the development team to validate and ensure that no major issue exists.
  - Smoke test checks that there is no defects that will prevent the testing team to test the application in detail.

- **Graphical User Interface (GUI) Testing**
  - Validates the GUI as per the business requirements.
  - Includes the size of the buttons and fields and alignment of elements.
  - It also validates the GUI after user interactions like hovering and clicking.

- **Regression Testing**
  - Testing of the application as a whole for the modification of any module of functionality.

- **Beta Testing**
  - Formal type of testing which is carried out by the customer.
  - Performed in real environment before releasing the product to the market for the actual end-users.

- **User Acceptance Testing (UAT)**
  - Performed by the client.
  - Verifies whether the end to end flow of the system matches the business requirements and caters the needs of the end-user.

- **[Exploratory Testing](https://docs.google.com/spreadsheets/d/1on0JQAGPa5B-daGO5_g9lCXXvJkWyb5UrIhdZUWpE04/edit#gid=0)**
  - Informal testing performed by testing team.
  - Performed without documentation and test cases.
  - Its objective is to explore the application and look for defects that exist in the application.

- **Spot Testing**
  - A test limited to a few key or sample points or a relatively small percentage of random spots.
  - A test conducted on the spot to yield immediate results

- **End-to-End Testing**
  - Involves testing of a complete application environment in a situation that mimics real-world use, such as...
      - interacting with a database
      - using network communications
      - interacting with other hardware, applications, or systems if appropriate.
---


## Examples of Non-Functional Testing

- **Performance Testing**
  - Checks whether the system meets the performance requirements.

- **Load Testing**
  - Checks how much load or maximum workload a system can handle without any performance degradation.

- **Stress Testing**
  - Done when a system is stressed beyond its specification in order to check how and when in fails.
  - Performed under heavy load.

- **Security Testing**
  - Checks if the software or application or website is secured from internal and external threats.
  - Checks how the software...
    - behaves for any hackers attack and malicious programs; and
    - is maintained for data security after a hacker attack

- **Compatibility Testing**
  - Validates how the software behaves and runs in different environments.
  - Ensures that software can run on different configurations, database, browsers and versions. 

- **Install/Uninstall Testing**
  - Done ion full, partial or upgrade install/uninstall processes on different operating system under different hardware or software environment.

- **[Usability Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/Usability-Testing)**
  - Checks the user-friendliness.

There are more types of testing than you can use. Visit this [page](https://www.softwaretestinghelp.com/types-of-software-testing/) to know more.

---

##### Source:
* Functional, Non-Functional and their Difference - [Functional Testing Vs Non-Functional Testing: What's the Difference?](https://www.guru99.com/functional-testing-vs-non-functional-testing.html)
* Types of Testing - [Types Of Software Testing: Different Testing Types With Details](https://www.softwaretestinghelp.com/types-of-software-testing/)
* Spot Testing - [Spot Test](https://www.merriam-webster.com/dictionary/spot%20test)