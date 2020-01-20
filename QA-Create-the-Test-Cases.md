# Test Cases

In this page:
* [What is a Test Case?](#What-is-a-Test-Case)
* [Steps in Creating a Test Case](#Steps-in-Creating-a-Test-Case)

Related Page/s:
* [Guidelines for Writing Test Cases](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Creating-Test-Cases)
---

## What is a Test Case?
* Set of conditions or variables under which a tester will determine whether a system under test satisfies requirements or works correctly. It can help find problems in the requirements or design of an application.
* Clarifies what needs to be done to test a system.
* Gives us the steps which we execute in a system, the input data values which we enter in the system along with the expected results when we execute a particular test case.
* It is not only concerned with the testers. It is used by every person involved in the software development process like the testing team, development team as well as the management team.

## Steps in Creating a Test Case
> According to Software Testing Second Edition of Ron Patton

### Plan your Test Case
* Carefully and methodically planning test cases is very important for four reasons:
   #### Organization
      * Test cases may have been created by several testers over the course of several months to years and the total number of test cases can amount to hundreds or thousands, proper planning will organize them so that all the testers and other project team members can review and use each test case effectively.
   * Repeatability
      * Without proper planning, it would be impossible to know what test cases were last run and exactly how they were run so that you could repeat the exact tests
   * Tracking
      * Without proper planning, it would be impossible to to answer the following questions:
        > * How many test cases did you plan to run?
        > * How many did you run on the last software release?
        > * How many passed/failed?
        > * Were there any test cases skipped?
        > * Etc
   * Proof of testing (or not testing)
      * Proper test case planning and tracking provides a means for proving what was tested

   #### Test Design
   * Test Design Specification 
      * Defines the testing approach.
      * Organizes and describes the testing that needs to be performed on a specific feature. It doesn’t, however, give the detailed cases or steps to execute or perform the testing.
      * Test Design Specs should address the following topics:
        > * Identifiers
        > * Features to be tested
        > * Approach
        > * Test Case Identification
        > * Pass/fail Criteria
      * To learn more, click [here](http://www.professionalqa.com/test-design-specification).
      * Click [here](http://dicom.nema.org/dicom/geninfo/GUIDELIN/TDV2L3.HTM) to see an example.

   #### Test Case
   * Test Case Specification
      * Documents the actual values used for input along with the anticipated outputs.
      * Identifies any constraints on the test procedure resulting from use of that specific test case.
      * Test Case Specs could include the following:
        > * Identifiers
        > * Test Item
        > * Input and Output Specifications
        > * Environmental Needs
        > * Special Procedural Requirements
        > * Intercase dependencies
      * To learn more, click [here](https://www.toolsqa.com/software-testing/test-case-specification/) or check [this](http://www.professionalqa.com/test-case-specification).
      * Click [here](http://dicom.nema.org/dicom/geninfo/GUIDELIN/TCTCPV2L.HTM) to see an example.

   #### Test Procedure
   * Test Procedure or Test Script
      * Defines the step-by-step details of exactly how to perform the test cases.
      * Here are some of the information that needs to be defined:
        > * Identifier
        > * Purpose
        > * Special Requirements
        > * Procedure Steps - Log, Setup, Start, Procedure, Measure, Shut down, Stop, Contingencies, etc.
      * To learn more, click [here](http://www.professionalqa.com/test-procedure).
