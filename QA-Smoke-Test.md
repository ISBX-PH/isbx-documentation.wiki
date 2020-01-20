# Smoke Test

In this page:
* [What is a Smoke Test?](#What-is-a-Smoke-Test)
* [Did the Build Passed the Smoke Test?](#Did-the-Build-Passed-the-Smoke-Test?)

---

## What is `Smoke Testing`?
* Also known as “Build Verification Testing”.
* Comprises of a non-exhaustive set of tests that aim at ensuring that the most important functions work.
* The result of this testing is used to decide if a build is stable enough to proceed with further testing.

## Did the Build Passed the Smoke Test?
* In smoke testing, the development team deploys the build in QA. The subsets of test cases are taken, and then testers run test cases on the build. The QA team tests the application against the critical functionalities. These series of test cases are designed to expose errors that are in build. 
   * If these tests are passed, the QA team continues with their testing.
   * Any failure indicates a need to handle the system back to the development team. Whenever there is a change in the build, we perform Smoke Testing to ensure stability.

---

Source/s:
* [What is Smoke Test](http://softwaretestingfundamentals.com/smoke-testing/)
* [Pass/Fail](https://www.guru99.com/smoke-testing.html)