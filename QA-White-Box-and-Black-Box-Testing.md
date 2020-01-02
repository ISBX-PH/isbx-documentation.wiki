In this page:
* [White Box Testing](#White-Box-Testing)
* [Black Box Testing](#Black-Box-Testing)
  * [Static and Dynamic Testing](#Static-and-Dynamic-Testing)
     * [Static Black Box Testing: Testing the Specification](#Static-Black-Box-Testing-Testing-the-Specification)

Also See:     
* [Dynamic Black Box Testing: Testing the Software](https://github.com/ISBX-PH/isbx-documentation/wiki/Dynamic-Black-Box-Testing-Testing-the-Software)

---
## White-Box Testing

- Also known as "*Clear Box Testing*", "*Open Box Testing*", "*Glass Box Testing*", "*Transparent Box Testing*", "*Code-Based Testing*" or "*Structural Testing*".
- Internal structure/design/implementation of the software is known to testers.
- Testing beyond the user interface.
- Definition from ISTQB: **Testing based on an analysis of the internal structure of the component or system**.

### Levels Applicable To:
- **Unit Testing** - for testing paths within a unit.
- **Integration Testing** - For testing paths between units.
- **System Testing** - for testing paths between subsystems.
> However, it is mainly applied to Unit Testing.
---


## Black-Box Testing
- Type of testing where the tester only knows what the software is supposed to do and not how it operates

### Static and Dynamic Testing
- **Static Testing** - refers to testing something that's not running -- examining and reviewing it.
  - i.e. kicking the tires of a car, checking the paint and looking under the hood.
- **Dynamic Testing** - running and using the software.
  - i.e. starting the car, listening to the engine and driving down the road.

### Static Black Box Testing: Testing the Specification
- **Specification**
  - Is a document, not an executing program, so it's considered **static**.
  - Created using data from many sources - usability studies, focus groups, marketing input, etc.

### High Level Review of the Specification
- The first step in testing the specification is to *stand back and view it from high level*. 
  - Examine the spec for large fundamental problems, oversights and omissions.
  - Do some research, if needed, to better understand what the software do.

  #### Pretend to be the Customer
  - Understand the customer's expectations. Gaining some familiarity with the field the software applies to would be a great help.
     > If you don't understand a portion of a spec, don't assume that it's correct and go on. You will use this spec to design your tests, so you will have to understand it.

  #### Research Existing Standards and Guidelines
  - The following are some examples of standards and guidelines to consider:
    - Corporate Terminology and Conventions;
    - Industry Requirements;
    - Government Standards;
    - Graphical User Interface (GUI); and
    - Security Standards.

    > As a tester, you need to test that the correct standards are being used and that none are overlooked.

  #### Review and Test Similar Software
  - To better understand your product, understanding a similar software (could be a competitor or something similar) could help.
  - Some things to look for when reviewing competitive products include...
    - Scale;
    - Complexity;
    - Testability;
    - Quality/Reliability; and
    - Security

### Low Level Specification Test Techniques
- Once you have a better understanding of what the product is, you can move on to testing the specs at a lower level.

  #### Specification Attributes Checklist
  - Complete
  - Accurate
  - Precise, Unambiguous and Clear
  - Consistent
  - Relevant
  - Feasible
  - Code-free
  - Testable
    > Ask yourself if the words and pictures you're reviewing in the specs have these attributes. If they don't, you've found a bug that needs to be addressed

  #### Specification Terminology Checklist
  - The appearance of the following words often signifies that a feature isn't yet completely thought out. Look for theses words and review how they're used in context, the spec may go on to clarify or elaborate them or may leave them ambiguous - in which case, you've found a bug:
    - **Always, Every, All, None, Never** - denotes something is certain or absolute. Make sure that it is, indeed, certain
    - **Certainly, Therefore, Clearly, Obviously, Evidently** - tend to persuade you to accept something as given. 
    - **Some, Sometimes, often, Usually, Ordinarily, Customarily, Most, Mostly** - too vague. 
    - **Etc., And So Forth, And So On, Such As** - Not testable.
    - **Good, Fast, Cheap, Efficient, Small, Stable** - Unquantifiable and not testable. They must be further defined.
    - **Handled, Processed, Rejected, Skipped, Eliminated** - Can hide large amounts of functionality that needs to be specified.
    - **If... Then... (but missing Else)** - What will happen if the "if" doesn't happen?
---


Sources:
- White Box Testing - [White Box Testing](http://softwaretestingfundamentals.com/white-box-testing/)
- Black Box Testing - Chapter 4 of Software Testing (Second Edition) by Ron Patton