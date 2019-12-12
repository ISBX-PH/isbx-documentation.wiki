In this page:
* [Dynamic Black Box Testing: Testing the Software](#Dynamic-Black-Box-Testing-Testing-the-Software)
   * [Test-to-Pass](#Test-to-Pass)
   * [Test-to-Fail](#Test-to-Fail)
   * [Equivalence Partitioning](#Equivalence-Partitioning)
   * [Data Testing](#Data-Testing)
   * [State Testing](#State-Testing)
   * [Other Black Box Test Techniques](#Other-Black-Box-Test-Techniques)
---

## Dynamic Black Box Testing: Testing the Software 

- Commonly known as **behavioral testing**.
- Testing software without an insight of the code.
- Requires some *requirement document* or *product specification*
  - If you don't have the document or specs, use *exploratory testing*. 

### Test-to-Pass and Test-to-Fail

- Two fundamental approaches in testing a software

  #### Test-to-Pass

  - Approach where an app is tested using specific user-flow instructions
  - Typically used when an app is either in its proof of concept or is in its infancy and is so fragile that any deviation from controlled steps is likely to produce a fatal error
    - i.e. Press button A, then press button B, then press the Submit button

  #### Test-to-Fail

  - Involves testing a feature in every conceivable way possible

  - Once an app evolved beyond the initial proof of concept phase, it should be tested to fail

    Why? Because beyond that point, testing to pass is misleading at best. Too often we've heard a dev ask us, "*But, why would you even do that with that feature?* and every time we tell them, "*The better question is: Why did you let me?*". It is the role of a QA to **force clarity**, and we that best by testing to fail.

  - Entails pushing a product to its limits by running it through a range of demanding scenarios

    - i.e. Press button A or B twice before clicking Submit

    > Note: When designing and running your test cases, always run the test-to-pass cases first. It's important to see if the software fundamentally works before you throw the kitchen sink at it. You might be surprised how many bugs you find just using the software normally.
---


### Equivalence Partitioning 

- Sometimes called *equivalence classing*.

- Process of methodically reducing the huge (infinite) set of possible test cases into a much smaller, but still equally effective, set.

- Equivalence partitioning can be subjective. 

  > Notes:
  >
  > - An equivalence class or partition is a set of test cases that tests the same thing or reveals the same bug.
  > - When looking for equivalence partitions, think about ways to group similar inputs, similar outputs and similar operations of the software. These groups are your equivalence partitions. 
  > - If you equivalence partition too far in your effort to reduce the number of test cases, you risk eliminating tests that could reveal bugs.
---



### Data Testing

- The simplest view of a software is to divide it into two parts: 1) the data and 2) the program.

  - **Data** - keyboard input, mouse clicks, disk files, printouts, and so on.
  - **Program** - executable flow, transitions, logic and computations.

- Checking that the user inputs, outputs and any interim results internal to the software are handled correctly.

  #### Boundary Conditions

  - Process of testing between extreme ends or boundaries between partitions of the input values.
    - i.e. Start - End, Lower - Upper, Maximum - Minimum values.
  - In Boundary Testing, Equivalence Partitioning plays a good role


  *To learn more about boundary conditions, visit this [page](https://www.guru99.com/equivalence-partitioning-boundary-value-analysis.html) or read pages 70-79 (Chapter 5) of Software Testing (Second Edition) by Ron Patton*.

---


### State Testing

- A condition or mode that the software is currently in.

  #### Testing the Software's Logic Flow

  - **Creating a State Transition Map**

    - May be provided as a part of the product specification.

    - A state transition map should show the following items:

      a. Each unique state that the software can be in.

      b. The input or condition that takes it from one state to the next.

      c. Set conditions and produced output when a state is entered or exited.

  - **Reducing the Number of States and Transitions to Test**

    - There are five ways to do this:
      1. Visit each state at least once.
      2. Test the state-to-state transitions that look like the most common or popular. Some user scenarios will be more frequently used than others.
      3. Test the least common paths between states because these paths are more likely to be overlooked by the designers and programmers.
      4. Test all the error states and returning from the error states.
      5. Test random state transitions.

  - **What to Specifically Test**

    - Testing state and state transitions involves checking all the state variables - the static condition, information, values, functionality and so on that are associated with being, moving to and from that state. 

  #### Testing States to Fail

  - **Race Conditions and Bad Timing**

    - **Race condition problems** - when two or more events line up just right and confuse software that didn't expect to be interrupted in the middle of its operation - in other words *bad timing*.

      > Race condition testing is difficult to plan for, but you can get a good start by looking at each state in your transition map and thinking about what outside influences might interrupt that state. 

  - **Repetition, Stress and Load**

    - **Repetition Testing** - involves doing the same operation over and over.

      > The main reason for doing repetition testing is to look for[ *memory leaks*](#Memory-Leaks).

    - **Stress Testing** - running the software under less-than-ideal conditions like low memry, low disk space, slow CPUs, etc.

      > The goal of this test is to starve the software and limit them to their bare minimum.

    - **Load Testing** - operates the software with the largest possible data files. 

      > The goal is to feed the software with all that it can handle
---


### Other Black Box Test Techniques

- Behave like an inexperienced or new user
- Look for bugs where you've already found them
- Think like a hacker
- Follow experience, intuition and hunches

---
###### Memory Leaks 

- Common software problem happens when computer memory is allocated to perform an operation but isn't completely freed when the operation completes. The result is that eventually the program uses up memory that it depends on to work reliably. When an app worked slower and slower or starts to behave eratically, it's likely due to memory leak
---
###### Sources:
- Black Box Testing - Chapter 4 of Software Testing (Second Edition) by Ron Patton
- Test-to-Pass and Test-to-Fail - [Testing to Pass vs. Testing to Fail](https://www.betabreakers.com/testing-to-pass-vs-testing-to-fail/)
- Test-to-Pass and Test-to-Fail Note - Chapter 5 of Software Testing (Second Edition) by Ron Patton
- Equivalence Partitioning - Chapter 5 of Software Testing (Second Edition) by Ron Patton
- Data Testing - Chapter 5 of Software Testing (Second Edition) by Ron Patton
- State Testing - Chapter 5 of Software Testing (Second Edition) by Ron Patton
- Other Black Box Testing Techniques - Chapter 5 of Software Testing (Second Edition) by Ron Patton