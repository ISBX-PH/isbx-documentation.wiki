# ISBX Workflow


-----

## To Do


-----

## Development

__Git Flow__. Typically there are four types of branches:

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

### What does a [QA](https://github.com/ISBX-PH/isbx-documentation/wiki/Software-Tester) Do?
* During Development
   - Requirements Gathering
   - [Test Planning](https://github.com/ISBX-PH/isbx-documentation/wiki/Test-Planning)
* After Code Review (Build Released)
   - Smoke Test
   - Feature Verification
* During Testing
   -  [Types of Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/Types-Of-Testing), [White Box and Black Box Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/White-Box-and-White-Box-Testing)
   - [Reporting a bug](https://github.com/ISBX-PH/isbx-documentation/wiki/Creating-Tickets)
   - [Retesting a ticket](https://github.com/ISBX-PH/isbx-documentation/wiki/Ticket-Testing)
   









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