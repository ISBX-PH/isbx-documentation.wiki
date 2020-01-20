# TestRail
> Login [here](https://isbx.testrail.com/index.php?/auth/login/)

In this page:
* [Dashboard](#Dashboard)
   * [User-Profile](#User-Profile)
   * [Help & Feedback](#Help--Feedback)
   * [Project Dashboard](#Project-Dashboard)
* [To Do](#To-Do)
* [Milestones](#Milestones)
* [Test Suites](#Test-Suites)
* [Test Cases](#Test-Cases)
* [Test Plan](#Test-Plan)
   * [Add a Test Plan](#Add-a-Test-Plan)
* [Test Runs](#Test-Runs)
   * [Add a Test Run](#Add-a-Test-Run)
* [Test Results](#Test-Results)
* [Reports](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-TestRail-Project-Reports)
   * [Types](#Types)
   * [Create Report](#Create-Report)

---

## Dashboard
* After logging into TestRail, you will land into the Dashboard page. 
* Dashboard has different links at top right and those are same across all pages − Working on, <User Name> for settings and Logout, Help & Feedback, Email, Twitter and Blog section.
* Dashboard displays an activity graph of all projects on daily basis. It also displays all listed projects name (active and completed projects). User can navigate to any of project by clicking on name.

_Note: Only the users with the admin role can add new projects to TestRail._

### User Profile
* By clicking on the profile name → My settings, user can view his personal profile in edit mode. User can modify following fields
   * Full Name
   * Email Addresses
   * Languages
   * Locale
   * Password
* After making changes , click on Save Settings to apply all changes.
* By clicking on Logout, user will get back to login page and won’t able to access project details without logging back in.

### Help & Feedback
* TestRail provides many useful ways to interact with users. it has User Guide, Videos, Support Forums, Keyboard Shortcuts etc. User can access blogs, follow on Twitter and can subscribe for Newsletter of Gurock.

### Project Dashboard
* Once user clicks on Project Name, it displays dashboard of project.
* This dashboard also has an activity chart which shows the daily activities performed in the project.
* You can also see test runs and milestones list along with shortcut button to add test runs and milestones for the project.
* You should see a navigation bar that provides different functionalities − Overview, to do, Milestones, Test Runs & Results, Test Cases, Reports

---

## To Do
* Once a test has been assigned to a user, the test appears on the user's todo list
* Every user has its own todo list for each project she's working on, while the Dashboard provides a quick way to see the user's todos for all projects. 
* The todo page can also be used to view the todos of other team members or the entire team at once, providing an easy way for team leads to assign tests to team members with the least workload.

---

## Milestones
* A milestone can be any project milestone you deem to be important, such as a planned public software release, an internal test version or a new beta release for an important customer.
* Once you have added a project milestones to TestRail, you can assign test runs to specific milestones.
     * Assigning test runs to milestones has the advantage that you can easily track the milestones' test results and progress separately.

---

## Test Suites
* A collection of test cases and is often created for specific project modules or areas.
* How you organize your test suites depends on the size of your project.
* If you have a lot of test cases for a project module, it is recommended to further break down your test suites and create suites for specific features or functionality.
* Ideally, a test suite consists of 50-1000 test cases.

---

## Test Cases
A test case in TestRail consists of a description of the test's prerequisites, a list of test steps and the expected result.
* In TestRail, test cases are organized into test suites.

[Here](https://github.com/ISBX-PH/isbx-documentation/wiki/Creating-Test-Cases) are some notes in creating test cases.

---

## Test Plan
* Test plan allows to execute multiple test runs either many test suites or validation test against multiple configurations. 

### Add a Test Plan
* Go to _Test Runs & Result_ tab
* Click on the **Add Test Plan** button present at right side bar. It opens _Test Plan_ page where user should enter Name, Milestone and Description.
* You should add a test suite inside the test plan. There will be an advisory below that says "_Please select the test suites for this plan from the sidebar_" 
* Click on **Add Test Suites** button present at side bar. It will open a modal where you can select an available test suite. You can only add one at a time.
* Click on **Configurations** to configure test suites. It opens select configuration pop up along with details of available configuration.
     * If required configuration is not present, you can add new configuration by clicking on **Add Group** or **Add Configuration** link present at the pop up.
     * Enter the name and click on **Add Group/Configuration** and after that click on OK. User can see the selected configuration against each test suite.
* Click on **Add Test Plan** button as displayed in below screenshot. This will create a test plan with test runs based on the added test suites and configurations.

---

## Test Runs
### Add a Test Run
* To add test run in Test Runs & Results tab, following steps should perform
     * Go to Test Runs & Results tab
     * Click on Add Test Run
     * It opens Add Test Run page where user can enter the following:
          * Name
          * Milestone
          * Assigned To 
          * Description
     * Select test cases - there are 2 options:
          * **Include all test cases** (If new test cases are added, they will be automatically included in this run)
          * **Select specific test cases** − (New test cases are not automatically added to this run in this case)
               * If this option is selected, click on change selection - It opens select cases wizard with all available test cases.
               * User can select entire section or specific test cases from each section - user can see number of test cases included
     * Click Add Test Run

---

## Test Results
### Status
* The following test statuses are available by default in each test case in a test run:
     * **Untested** - This is the status by default. Once a test result has been added to a test, it can never receive the Untested status again.
     * **Passed** - when a tester verified the test steps and the expected results.
     * **Failed** - when one of the specified test steps resulted in an error or if the expected result differs from the actual test result.
     * **Retest** - If a developer or tester determines that a test should be tested again, she marks the test as Retest. E.g., if a test originally failed and the developer fixed the problem, the developer can mark it to be retested.
     * **Blocked** - signals that a test cannot be executed currently because of some external dependency (such as a bug that needs to be fixed before being able to complete to test).

### Comment
* This field is mandatory, you can add a comment that will describe your test result

### Steps
* You can add separate statuses for each step in a test case, the statuses are the same with the test case status mentioned above.
* You can also enter "Actual Results" after each "Expected Results"

### Assign To
* You can assign the test case to you or to another team member

### Elapsed Time
* You can manually enter the time you spent in testing the test case or you can click the start button and pause/stop it after you have tested the test case

### Defects
* If there is an issue found that is related to the test case, you can add the ticket number in the Defects field.

---

## Reports
### Types
#### Cases
* Reports related to test cases design.
     1. **Activity Summary** - summary of new and updated test cases.
     2. **Coverage for Reference** - test case coverage for references in coverage matrix.
     3. **Property Distribution** - summary of test cases, grouped by attributes as:
          * Priority;
          * Created By; 
          * Template;
          * Type; etc
     4. **Status Tops** - test cases with the highest amount of results for the selected statuses, grouped by status.

#### Defects 
* These reports are related to defects found.
     1. **Summary** - found defects for a milestone, test plans or test runs.
     2. **Summary for Cases** - found defects for test cases in coverage matrix.
     3. **Summary for References** - found defects for references and their test cases in a coverage matrix.

#### Results
* These reports are related to test run results.
     1. **Comparison for Cases** - shows the results for test cases in a coverage & comparison matrix.
     2. **Comparison for References** - result for test cases in a coverage & comparison matrix.
     3. **Property Distribution** - tests, grouped by a selected attribute, for a given project, milestone or specific test run.

#### Summary
* Progress at milestone, plan or cases level.
* Shows the summary and overview for:
     1. **Milestone**
     2. **Plan**
     3. **Project**
     4. **Runs**

#### Users
* **Workload Summary** - current workload for the users of entire project, a specific milestone or test runs.

### Create Report
* Go to the report tab and click one of the listed reports at right side, or navigate to Overview, Test Runs & Results or Test Cases tab and click on Report icon. It will display the Add Report page with the following fields and sections:
     * Name
     * Description
     * Report Option - you can select the characteristic of Report here. 
          * Grouping and Changes
          * Sections
          * Test Cases  
     * Access & Scheduling - you can define privacy and schedule the generation time of the report repeatedly here.
* Once all the selections and fields are completed, click on Add Report button. It will add the report into Report tab.

Once a test run has been completed, you can close it from the run's edit page. Tests of a closed run cannot be edited or changed, changes in associated test cases will not be also applied.

----
If you want to learn more about TestRail, you can visit [this](https://www.tutorialspoint.com/testrail/index.htm) page.