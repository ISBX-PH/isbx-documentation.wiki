# What is a Test Case? 
* Set of conditions or variables under which a tester will _determine whether a system under test satisfies requirements or works correctly_. It can _help find problems_ in the requirements or design of an application.
* Clarifies what needs to be done to test a system.
* Gives us the steps which we execute in a system, the input data values which we enter in the system along with the expected results when we execute a particular test case.
* It is not only concern with the testers. It is used by every person involved in software development process like the testing team, development team as well as the management team.


# Guidelines for writing test cases
## 1. Understand Requirements
Do not assume any requirements on your own. If there are unclear, misleading or incomplete requirements, feel free to ask questions to your business analyst or project manager. Don’t ask developers about this.

### Requirements
1. **Wireframes** - (aka page schematic or screen blueprint) is a visual guide that represents the skeletal framework of a website
2. **Comps** - a comprehensive layout or comprehensive, usually shortened to comp, is the page layout of a proposed design as initially presented by the designer to a client
3. **Others** (If available)
    * **Business Rules** - describes the operations, definitions and constraints that apply to an organization
## 2. Prior to design, the test cases figure out all the features of the application.
## 3. Ensure that test case covers all functionality mentioned in requirement document.
## 4. Generic test cases should be collected and combined together
* This helps to minimize the effort of writing standard common test cases every time and can be used over the project life cycle.
* Avoid repetition of test cases which helps to get the exact scope of testing
## 5. Define test priority
* Testing Priority should be assigned to each test case.
* Select the Test case priority depending upon how important the test case is for that Feature, component or the product.
## 6. Group
* As end users or clients are always interested in reports, so test cases should be grouped properly, so that end user will come to know about the Quality of the product based on test case execution (number of test cases Pass/Failed).
## 7. Maintain Simplicity
* All your test cases should be simple and easy to understand. 
* Don’t write explanations like essays. 
* Be to the point.
## 8. Input Data
* Your test cases should validate range of input data. 
* Also check how system behaves in the normal & abnormal conditions.
## 9. Concentrate on real life scenarios
* While writing test cases you should concentrate on real life scenarios first which end user going to use day to day life activity and accordingly test cases should be prepared.
## 10. Every test case may or may not have defect linked but each defect should have test case linked.

# Questions we can easily answer when we use test cases
We can get the answers of the questions below from test cases and get a sense of the product and where it stands. The questions are:
* Which modules have been tested?
* How many test cases have been executed?
* How many modules or features are stable?
* Which modules need more work according to number of defects found in respective modules?
* Are sufficient input combinations exercised and covered in test cases?
* Does the app give out correct error messages if the user does not use it the way it was intended to be used?
* Is the app tested on different browser or different platforms for mobile to test compatibility?
* Does the UI conform to the specifications?
* Are the features traceable to the requirement spec? Have all of them been covered?
* Are the user scenarios traceable to the use case document? Have all of them been covered?
* Are the test cases good enough? Are they finding defects?
* Is software ready to move to production? Is testing enough?
* And finally, what is the quality of the application?

If one can get proper answers of the above questions we can comment on the stability of the whole application. We can use this as a checklist to ensure that we have not missed anything. It is also important to measure test coverage.

### Sources:
* [Importance of test cases ](https://blog.e-zest.com/why-test-cases-are-so-important/)
* [Importance of test case in software testing](https://www.oodlestechnologies.com/blogs/The-importance-of-Test-Case-In-Software-Testing/)
* [Wireframe](https://en.wikipedia.org/wiki/Website_wireframe)
* [Comps](https://en.wikipedia.org/wiki/Comprehensive_layout)
* [Business Rules](https://en.wikipedia.org/wiki/Business_rule)
* [Test Cases](http://softwaretestingfundamentals.com/test-case/)
* [Guidelines for writing test cases](http://www.softwaretestingclass.com/tips-guidelines-for-writing-test-cases/)

