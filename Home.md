# ISBX Software Development
-----


## Project Team Composition

Here is an organizational chart of a typical project team:

![](https://github.com/ISBX-PH/isbx-documentation/blob/master/ProjectTeamComposition3.png?raw=true)

* The number of platform teams is dependent on what the project requires.
* Platform Team Size is usually 2 (including the lead), one is much senior than the other as both as a guide and mentor.
* Sometimes the Server Team is merged with the Web team.
* Sometimes a team doesn't have lead and usually have a "guide" from other projects.


### Duties and Responsibilities

#### Project Manager

* Directly communicates with the client.
* Drafts the initial requirements, timeline, and the statement of work.
* Drafts the initial wireframes (usually done in SketchApp) where it contains the behavior of the software.
* Drafts the initial comps (usually done also in SketchApp) where it contains what the software should look like.

#### Project Lead

* Aids the Project Manager in making decisions like providing estimates.
* Provides architectural structure of the project (i.e. server-client communication/interaction)
* Maintains consistent experience for both front-end platforms (iOS and Android)
* Provides necessary resources/access for the team (i.e. Signing Keys, Developer Console, Access)

#### Platform Lead

* Has the control over the platform's architecture
* Divides high-level requirements into smaller tasks
* Directs the team the flow or which tasks should be done first
* Senior or lead level status where he can mentor his subordinates

#### QA Lead

* Maintains the latest requirements and test cases
* Officiates test plans, regression testing, etc
* Reports to each platforms for its statuses


-----

## Agile Software Development

The overall software development process is divided into iterations, usually 1-2 weeks. And usually at the end of each iterations the teams submit their builds for review. In a daily basis, usually in the morning each of the members of the team announces: What they did, what they are doing, and for any impediments they encounter.

The project manager, gives high-level goals for each iterations. And the project lead checks, manages, and coordinates with the different platform teams like Server API, and keeping all of the platforms in the same page. The platform leads will then chop the high-level goals into small bits and pass into the junior developers.


-----

## Requirements
### Business Requirements

#### Initial Requirements

The project starts when a client contacts the company or the company makes a software proposal to the client. During this time the client tells to the project manager his visions about the project. And usually two artifacts are made:

* __Wireframes__ - Usually made using SketchApp. It contains the behavior of the app or the websites.
* __Comps (or compilation)__ - Usually made recently using SketchApp. It contains what the app or the website looks like.

Once both the client and the project manager agrees on the specifications, they go now with the estimation. Usually, the project manager a project lead to make an estimate for the project. Once the wireframes, comps, and estimates are ready, then the statement of work is signed and the project now starts.

The first meeting would be called the kick-off meeting where every team member would see each other, optionally including the client. And also provide the initial requirements of the project. During the early phases of the project normally:

* __Engineering Department__ - Setup project, including CI/CD systems.
* __QA Department__ - Create test cases, [Automation Setup](https://github.com/ISBX-PH/isbx-documentation/wiki/Automation-Setup)

This may include also onboarding new Developers/QAs in their [First Day @ Work](https://github.com/ISBX-PH/isbx-documentation/wiki/First-Day-@-Work)


#### On-Going Requirements

And as the project continues, the requirements evolves also:

* Every design decisions made during the development of the software.
* Every unforeseen edge cases and recommended and agreed behavior.
* Every modifications made by the client and project manager during review.

Sometimes the comps and wireframes are updated. But the most updated requirements are in the QA's Test Cases.


### Technical Requirements

During the development phrase, the server team usually provides an API documentation, either manually (using Google Docs) or automated (through the 3rd party libraries. They sometimes produce also Server/AWS documentations which contains the different servers, their configurations, and connections with each other. Meanwhile the test cases are also available to the developers. These documents serves as a reference and guide for the developers.


#### Android Requirements

Additionally for Android, recently they are mostly using Model-View-ViewModel approach. With heavy influence with Clean Code.


### Requirements Management

Requirements are divided into smaller requirements to be distributed to the team. To manage all these requirements Jira is used. These requirements are called tickets in Jira, and there are four column where each tickets go through (much like the Kanban System):

* __To Do__. Tickets that are not yet started by is included in the current iteration.
* __Development__. Ticket is currently being worked upon.
* __Code Review__. Work is being reviewed by a senior.
* __QA__. Ticket is ready or currently being tested by the QA.
* __Done__. Ticket is verified to be working.

There's another section where ticket can reside is the backlog. Where these are tickets that are planned to be worked but not yet on the current iteration.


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

### CI/CD

To automate the developer and QA process, CI/CD is implemented. The continuous integration (known as CI), is responsible for automatically testing the pushed codes. It does various tests like building, linting, testing (unit, integration, e2e). 

While the continuous deployment (known as CD), is responsible for sending out builds. It can be deployed to multiple platforms like Google Drive, Beta, App Distribution and more. On some projects they have snapshots where after merging a code to the main branch, it will automatically send QA a build for immediate testing.

Two CI/CD solutions are available:

__Jenkins__:

* **PRO**: Since it is hosted locally, you have complete control of the machine.
* **PRO**: In turn, can test Mobile Emulators.
* **PRO**: Runs fast unlike Docker-based solutions.
* **CONS**: Highly dependent on the internet connection.
* **CONS**: Can be affected by power interruptions.
* **CONS**: Hard to access outside the office.
* **CONS**: Has a learning curve configuring it.

__Bitbucket Pipelines__:

* **PRO**: Not affected by internet and power issues.
* **PRO**: Can be accessed publicly.
* **PRO**: Simple configuration
* **CONS**: Slow, and cannot run emulators.

Most of the Mobile Projects uses Jenkins due to its power/control, but for other simpler projects, Bitbucket Pipelines would suffice.


-----

## Software Testing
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
