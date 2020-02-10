# ISBX Workflow

-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/Workflow.png)

-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderToDo.png)

Gather requirements as much as possible, gather what is, and what wanted to happen:

* Understand existing conditions. (Ex: App/OS Version, Supported Devices, Server Environments, etc.)
* Understand who are the actors (or users) of the particular ticket. (Ex: Admin, User, Super Admin, etc.)
* Understand what wanted to happen. (Ex: Button clicks, Field Inputs, What to Display, etc.)
* Understand what are the acceptable criteria. (Ex: Constraints, Conditions, Limits, etc.)

If the requirements are unclear (or cannot be reproduced), communicate to the creator of the ticket (or team) for more clarifications. Other sources for requirements could be (but not limited to):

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

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderDevelopment.png)

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/ISBXGitFlow.png)

### Git Flow

Once finished knowing the needs to be done, the Git flow is the branch out from the main branch, do the work in the separate branch then merge it back to the main branch through pull request. Here is an example of branching out from the main branch:

```
git checkout master
git pull
git checkout -b feature/login-api-integration
```

Typically the different branches are:

* __Main Branch__ - Usually the `master` or `develop` branch.
* __Feature Branches__ - Usually have a prefix of `feature/`.
* __Bug Fix Branches__ - Usually have a prefix of `hotfix/`.

After creating a branch, start coding and occasionally do some commits. Here is an example of making a commit:

```
git add .
git commit -m "ABC-123: Implemented Login Logic"
git push
```

**Reminders**:

* When creating branches and making commits, there's naming convention to be followed [(See Naming Conventions) ](https://github.com/ISBX-PH/isbx-documentation/wiki/Naming-Conventions)
* Do this at a regular interval: (1) Commit and Push your codes (2) Log your work. This is important specially in the scenario where you won't be able to work the next day, as someone could easily cover you.


### Best Coding Practices

For every project, they'll have their own coding practices they adhere, it's better to:

* Look for `README.md` for agreed coding standards, formats, principles, disciplines, etc.
* Observe the general structure, architecture, or design pattern of the software.
* Ask your lead and teammates for peer review; jot down their review comments.
* Basically __DO YOUR BEST__, do not do anything that you already know is wrong (copy-pasting, hacks, quick fixes, etc.)

__Read a lot__. There are hundred of books, articles in the internet on how to code properly, here are some suggestions:

![Clean Coder](https://books.google.com/books/content/images/frontcover/ik0qCTVzl44C?fife=w200-h300) ![Code Complete](https://books.google.com/books/content/images/frontcover/LpVCAwAAQBAJ?fife=w200-h300)

* For videos (FREE): https://cleancoders.com/video-details/clean-code-episode-1
* For wikis: https://en.wikipedia.org/wiki/Best_coding_practices


-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderCodeReview.png)

### Make a Pull Request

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

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderQualityAssurance.png)

* [Manual Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Manual-Testing)
* Automated Testing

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

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderDone.png)

Not necessarily once a ticket is verified, but at the end of the day make an inventory what have you done. Other projects require and work log EOB, and other project usually have status meeting in the morning.