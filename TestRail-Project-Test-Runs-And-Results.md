# Test Runs
## Add a Test Run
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

# Test Results
* The following test statuses are available by default in each test case in a test run:
     * **Untested** - This is the status by default. Once a test result has been added to a test, it can never receive the Untested status again.
     * **Passed** - when a tester verified the test steps and the expected results.
     * **Failed** - when one of the specified test steps resulted in an error or if the expected result differs from the actual test result.
     * **Retest** - If a developer or tester determines that a test should be tested again, she marks the test as Retest. E.g., if a test originally failed and the developer fixed the problem, the developer can mark it to be retested.
     * **Blocked** - signals that a test cannot be executed currently because of some external dependency (such as a bug that needs to be fixed before being able to complete to test).

----

Once a test run has been completed, you can close it from the run's edit page. Tests of a closed run cannot be edited or changed, changes in associated test cases will not be also applied.

----
[Source](https://www.tutorialspoint.com/testrail/testrail_test_runs.htm)