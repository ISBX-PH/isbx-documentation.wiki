In this page:
* [Goal of Test Planning](#Goal-of-Test-Planning)
* [High Level Expectation](#High-Level-Expectation)
* [People, Places and Things](#People-Places-and-Things)
* [Definitions](#Definitions)
* [Inter-Group Responsibilities](#Inter-Group-Responsibilities)
* [What Will and Won't Be Tested](#What-Will-and-Wont-Be-Tested)

---


# Goal of Test Planning
* **IEEE Standard 829-1998 for Software Test Documentation**
    > To prescribe the scope, approach, resources, and schedule of the testing activities. To identify the items being tested, the features to be tested, the testing tasks to be performed, the personnel responsible for each task, and the risks associated with the plan. 
* The test plan is a by-product of the detailed planning process that's undertaken to create it. It's the planning process that matters, not the resulting document.
* Ultimate goal - To communicate (not to record) the software test team's intent, expectations and understanding of the testing that has to be performed.

# Test Plan Topics

## High Level Expectation
* Purpose of the test planning and the software test plan - To make the team members, including the programmers, technical writers and management know the reasons for the test planning and make sure they agree and support the process.
* Product being tested - complete understanding of the product and its scope. 
* Quality and reliability goals of the product - defined benchmark of the product or software, ie. "fast" - able to process 1 million transactions per second.

## People, Places and Things
* People working, what they do and how to contact them.
* The test plan should include names, titles, addresses, phone numbers, email addresses and areas of responsibility for all key people on the project. 
* If hardware is necessary for running the tests, where is it stored and how is it obtained. 
* This topic is best described as "_pointers to everything that a new tester would ask about_". 

## Definitions
* One of the largest problems that occurs within a project team us the ignorance of what common terms mean. 
* Test planning process is where the words and terms used by team members. Examples:
   * **Build**
     * A compilation of code and content that the programmers put together to be tested. 
     > Frequency of builds (daily, weekly) should also be defined as well as the expected quality level.
   * **Test Release Document**
     * Document from programmers with each build stating what's new, different, fixed and ready for testing. 
   * **Alpha Release** 
     * Build intended for limited distribution for demonstration purposes. 
     * The exact contents and quality level must be understood by everyone who will use the alpha release
   * **Beta Release**
     * Build intended for widespread distribution.
   * **Spec complete**
     * Schedule date when the specification is supposedly complete and will no longer change. 
   * **Feature complete** 
     * A schedule date when the programmers will stop adding new features to the code and concentrate on bug fixing.
   * **Bug Committee**
     * A group that meets weekly to review the bugs and determine which ones to fix and how they should be fixed.

## Inter-Group Responsibilities
* Identify tasks and deliverables.
* The team's work is driven by many other functional group - programmers, project managers, technical writers, etc.
* The type of tasks that need to be defined are not the obvious ones. 

## What Will and Won't Be Tested
* Identify each component of the software and make known whether it will be tested. If it's not tested, there needs to be a reason it won't be covered. Example:
  > There may be components of the software that were previously released and have already been tested.

## Test Phases
* The test team will look at the proposed development model and decide whether unique phases, or stages, of testing should be performed over the course of the project. 
* The test planning process should identify each proposed test phase and make each phase known to the project team.
  > Note: Each phases must have criteria defined for it that objectively and absolutely declares if the phase is over and the next one has begun.

## Test Strategy
* Describes the approach used to test the software both overall and in each phase.

## Resource Requirements
* **People** - how many, what experience and expertise?
* **Equipment** - computers, test hardware, printers, etc.
* **Software** - word processors, databases, custom tools. 
* **Miscellaneous supplies** - Disks, phones, books, training materials, etc.

## Tester Assignments
* Identifies the testers responsible for each area of the software and for each testable feature.

## Test Schedule
* The test schedule takes all the information presented so far and maps it into the overall project schedule.

## Test Cases
* Test planning process will decide what approach will be used to write them, where they will be stored and how they'll be used and maintained. 

## Bug Reporting
* Process that will be used to manage the bugs needs to be planned so that each and every bugs is tracked from when it's found to when it's fixed.

## Metrics and Statistics
* Means by which the progress and success of the project and the testing are tracked. Examples:
   * Total bugs found daily over the course of the project.
   * List of bugs that still need to be fixed.
   * Current bugs ranked by how severe they are.
   * Total bugs found per tester.
   * Number of bugs found per software feature or area.

## Risks and Issues
* Identify potential problem or risky areas of the project - ones that could have an impact on the test effort.

---
Sources:
* Chapter 17 of Software Testing (Second Edition) by Ron Patton