# ISBX Workflow

-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/Workflow.png)

-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderToDo.png)

## Know the Problem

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

If the requirements are already fulfilled, move the ticket to the Code Review column and assign it to the code reviewer. But if the requirements doesn't line up (or clash together), discuss it with the team so everybody is aware.

## Know the Solution

Next is to analyze what needs to be done to fulfill the requirements:

* Does it needs to do something on the server-side?
* Does it needs to do something on the client-side?
* What access / credential does it needs? 
* What are the skills (and knowledge) needed?
* How long will it be developed?

If there are blockers found (or it will take too long), communicate to the immediate superior immediately. Know where to put (or how to put) the solutions also to make the overall architecture and design pattern consistent and stable. Here are some architectural patterns:

* [Microservices](https://en.wikipedia.org/wiki/Microservices)
* [Model–view–controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
* [Model–view–presenter](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93presenter)
* [Model–view–viewmodel](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel)

For more details about architectures and design patterns, here are some suggestions:

![Clean Architecture: A Craftsman's Guide to Software Structure and Design](https://books.google.com/books/content/images/frontcover/uGE1DwAAQBAJ?fife=w200-h300) ![Design Patterns: Elements of Reusable Object-Oriented Software](https://books.google.com/books/content/images/frontcover/6oHuKQe3TjQC?fife=w200-h300)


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

After creating a branch, start coding and occasionally do some commits. Here is an example of making and pushing commit:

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

* [ ] Have I followed any coding standards, styles, and formatting?
* [ ] Have I named the git branch correctly?
* [ ] Have I updated my git branch and resolved any merge issues?
* [ ] Have I thoroughly tested my work?
* [ ] Have I checked other components to see if it is still working correctly?
* [ ] Have I checked the CI for any errors/warnings?
* [ ] Have I included my work log in the ticket?
* [ ] Have I included the link to my pull request in the ticket?
* [ ] Have I transitioned the ticket to Code Review?
* [ ] Have I assigned the ticket to the appropriate assignee?
* [ ] Have I followed any extra instructions made by my superior? (unit test, test automation, test cases, documentations, etc.)

The code reviewer will then review your work and if the code is ok, then it will be merged. If not, then he'll leave a comment and return it back.


### Resolving Merge Conflicts

Merge conflicts usually happens when the branch/file to be merged is also changed. For the Pull Request to be successfully be merged, it needs to resolve from any merge conflicts. There are other tools to aid when dealing with merge conflicts but here's a basic/command line solution:

```
git checkout master                         # Go to the main branch
git pull                                    # Update from the repository
git checkout feature/login-api-integration  # Go to the branch
git merge master                            # Merge from the main branch
git mergetool                               # Open tool to aid in merge conflict
git commit                                  # Conclude the merging
git push                                    # Push to the repository
```


-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderQualityAssurance.png)

[Click here for Quality Assurance Portal](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Manual-Testing)


-----

![](https://github.com/ISBX-PH/isbx-documentation/raw/master/HeaderDone.png)

From time to time, make sure to ready a report what you are doing (or did). Either:

* Summarized Email at the end of the day.
* Work log for every Jira ticket.
* Face to face conversations.
* Daily meetings.

For the reports, here are the questions that needs to be answered:

* What did you do yesterday?
* What will you do today?
* Is there any obstacle blocking you?

Make the reports concise but yet specific: Direct to the point. For more details about reporting here are some suggestions:

![Scrum: The Art of Doing Twice the Work in Half the Time](https://books.google.com/books/content/images/frontcover/93tIAwAAQBAJ?fife=w200-h300) ![Essential Scrum: A Practical Guide to the Most Popular Agile Process](https://books.google.com/books/content/images/frontcover/3vGEcOfCkdwC?fife=w200-h300)