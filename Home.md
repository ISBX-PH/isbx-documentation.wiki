# ISBX Process
--------------


-----

## To Do


-----

## Development

### Git Flow

Typically there are four types of branches:

* `master` - Code that matches the production.
* `develop` - Code that is still under development.
* `feature/` - An individual feature.
* `hotfix/` - Usually bug fixes.

When developing a new feature, the Developers/QAs will branch out from the `develop` branch. And make commits to that separate branch. For its naming conventions, please check: [Naming Conventions](https://github.com/ISBX-PH/isbx-documentation/wiki/Naming-Conventions). Once they are finished with their feature (or bugfix), they'll make a Pull Request to the `develop` branch using this guideline: [Pull Request Checklist](https://github.com/ISBX-PH/isbx-documentation/wiki/Pull-Request-Checklist).

The platform lead will then review their work using this guideline also: [Code Review Guidelines](https://github.com/ISBX-PH/isbx-documentation/wiki/Code-Review-Guidelines) and if the code is ok, then it will be merged. If not, then he'll leave a comment and return it back to the junior developers. Sometimes after a pull request been merged, merge conflict arises, for that use this guide: [Resolving Merge Conflicts](https://github.com/ISBX-PH/isbx-documentation/wiki/Resolving-Merge-Conflicts)

-----

## Code Review


-----

## Quality Assurance

> Software testing is a critical job. With the size and complexity of today's software, it's imperative that software testing be performed professionally and effectively.

### Software Tester
> A [software tester](https://github.com/ISBX-PH/isbx-documentation/wiki/Software-Tester) is the **customer's eye**, they get to speak for the customer and must seek perfection

### Software Bugs
> A [software bug](https://github.com/ISBX-PH/isbx-documentation/wiki/Software-Bug) is an error, flaw or fault in a computer program or system that causes it to produce an incorrect or unexpected result, or to behave in unintended ways.

* [Reporting a bug](https://github.com/ISBX-PH/isbx-documentation/wiki/Creating-Tickets)
* [Retesting a ticket](https://github.com/ISBX-PH/isbx-documentation/wiki/Ticket-Testing)


### Types of Testing
> Here are some of the most common [types of testing](https://github.com/ISBX-PH/isbx-documentation/wiki/Types-Of-Testing)

* [White Box and Black Box Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/White-Box-and-White-Box-Testing)

### Planning Your Test Effort
> 
* [Test Planning](https://github.com/ISBX-PH/isbx-documentation/wiki/Test-Planning)
* [Writing and Tracking Test Cases](https://github.com/ISBX-PH/isbx-documentation/wiki/Writing-and-Tracking-Test-Cases)

### Testing Levels

|            |   __Unit__  | __Integration__ |    __E2E__    |
|------------|:-----------:|:---------------:|:-------------:|
| Difficulty |     Hard    |  Slightly Hard  |    Average    |
| Speed      | Really Fast |       Fast      | Somewhat Slow |

Explanation:

* __Unit Testing__ - 
* __Integration Testing__ -
* __End-to-End Testing__ -

### Testing Methods
#### Manual Testing
#### Automated Testing


-----

## Done