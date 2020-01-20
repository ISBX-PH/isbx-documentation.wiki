# ISBX Workflow


-----

## To Do _(upon receiving the ticket...)_

Gather requirements as much as possible, gather what is, and what wanted to happen:

* Understand existing conditions. (Ex: App/OS Version, Supported Devices, Server Environments, etc.)
* Understand who are the actors (or users) of the particular ticket. (Ex: Admin, User, Super Admin, etc.)
* Understand what wanted to happen. (Ex: Button clicks, Field Inputs, What to Display, etc.)
* Understand what are the acceptable criteria. (Ex: Constraints, Conditions, Limits, etc.)

If the requirements are unclear (or cannot be reproduced), communicate from the creator of the ticket (or team) for more clarifications. Other sources for requirements could be (but not limited to):

* From the Jira Ticket itself
* From the Wireframes & Comps
* From Meetings and Conversations
* And even from the QA Test Cases

If the requirements are already fulfilled, move the ticket to the Code Review column and assign it to the code reviewer. But if the requirements doesn't line up (or clash together), discuss it with the team so everybody is aware. Next is to analyze what needs to be done to fulfill the requirements:

* Does it needs to do something on the server-side?
* Does it needs to do something on the client-side?
* What access / credential does it needs? 
* What are the skills (and knowledge) needed?
* How long will it be developed?

If there are blockers found, communicate to the immediate superior immediately.


-----

## Development _(upon starting the work...)_

### Make a new Branch

If you'll start with the fix, go to your code and switch to the main branch and update it. Once it is updated, branch out from it using the Branch Naming Convention [(See Naming Conventions) ](https://github.com/ISBX-PH/isbx-documentation/wiki/Naming-Conventions).

Typically there are four types of branches:

* `master` - Code that matches the production.
* `develop` - Code that is still under development.
* `feature/` - An individual feature.
* `hotfix/` - Usually bug fixes.


### Make Your Fixes

While you are making fixing on the newly created branch, do this in a regular interval:

* Commit and Push your codes (using Commit Naming Convention [(See Naming Conventions) ](https://github.com/ISBX-PH/isbx-documentation/wiki/Naming-Conventions))
* Log your work


### Verify Your Fixes

Make a quick run if your fixes is actually working:

* Make sure it builds (if it has a CI server, make sure it builds)
* Make sure codes if properly formatted (Organize Imports, Format Codes, Remove Debug Codes)
* Make sure it didn't break other features

### Make a Pull Request

Please do the Pull Request Checklist first before making a Pull Request.


-----

## Code Review _(upon finishing your work...)_

Before making a Pull Request, make sure you followed this checklist:

1. Have I followed any coding standards, styles, and formatting?
2. Have I named the git branch correctly?
3. Have I updated my git branch and resolved any merge issues?
4. Have I thoroughly tested my work?
5. Have I checked other components to see if it is still working correctly?
6. Have I checked the CI for any errors/warnings?
7. Have I included my work log in the ticket?
8. Have I included the link to my pull request in the ticket?
9. Have I transitioned the ticket to Code Review?
10. Have I assigned the ticket to the appropriate assignee?
11. Have I followed any extra instructions made by my superior? (unit test, test automation, test cases, documentations, etc.)

The code reviewer will then review your work and if the code is ok, then it will be merged. If not, then he'll leave a comment and return it back.


### Fix Merge Conflicts

Given the number of developers that may be working on a project, it may be common to run into merge conflicts and being able to properly handle and resolve conflicts is a huge part of developing as part of a team.

Most merge are the result of people working the same file. If you are doing small commits, these conflicts are usually easy to resolve. It becomes very clear which one if not both changes need to stay in the code base. HOWEVER, you may run into situations where it is not so clear how to resolve this. Best practice is to reach out to the developer who's code you are conflicting with and understand what they were trying to do.

It's important to understand the context because you don't want to inadvertently resolve the conflict, but then revert someone else's work which may be a critical fix.

1. Update the "develop" branch `git checkout develop` & `git pull`
2. Go to you branch `git checkout <branch>`
3. Update your branch `git pull origin <branch>`
4. Do the merge `git merge develop`
5. Fix merge issues `git mergetool`

> At this point, many developers find that their IDE helps a lot with fixing merge issues. If you are using VSCode, then simply locate the files with the merge conflicts. VSCode will allow you to handle/manage conflicts very nicely.

6. Commit to conclude `git commit`
7. Push up the changes `git push origin <branch>`


-----

## Quality Assurance _(upon the PR is approved...)_

* [Manual Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Manual-Testing)
* Automated Testing

* Know the Basics 
  * [Quality Assurance and Software Testing: What's the Difference?](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-And-Testing)
  * [Software Quality Assurance and Software Testers](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Software-Tester)
      * [Goals](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Software-Tester#QA-Testers-Goal)
      * [Traits](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Software-Tester#Traits-of-a-Good-QA-Tester)
      * [Skills](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Software-Tester#Skills-of-a-Good-QA-Tester)
      * [Responsibilities](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Software-Tester#Responsibilities-of-a-QA-Tester)
  * [Software Bugs](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Software-Bug)
  * [Types of Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Types-of-Testing)
     * [White Box and Black Box Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-White-Box-and-Black-Box-Testing)
     * [Usability Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Usability-Testing)


* Know the Process
  * [Test Planning](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Test-Planning)
  * [Create Initial Test Cases](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Creating-Test-Cases)
    * [Tool](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-TestRail)
  * Testing
    * [Install App (mobile)](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Install-App-Using-Beta)
    * [Exploratory Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Exploratory-Testing)
    * [Report Found Bugs](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Creating-Tickets)
    * Verify Fixes/New Features
       * [Verify Fixes](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Ticket-Testing)
       * [Regression Test](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Regression-Testing)

* [EOD Report](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-End-of-Day-Report)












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

## Done _(upon the ticket is verified...)_

Not necessarily once a ticket is verified, but at the end of the day make an inventory what have you done. Other projects require and work log EOB, and other project usually have status meeting in the morning.