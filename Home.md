# Software Development Lifecycle


## Project Team Composition

![](https://github.com/ISBX-PH/isbx-documentation/blob/master/ProjectTeamComposition3.png?raw=true)

### Responsibilities

#### Project Manager

* Gives deadlines

#### Project Lead

* Provides architectural structure of the project (i.e. server-client communication/interaction)
* Maintains consistent experience for both front-end platforms (iOS and Android)
* Provides necessary resources/access for the team (i.e. Signing Keys, Developer Console, Access)

#### Platform Lead

* Has the control over the platform's architecture
* Divides high-level requirements to smaller tasks
* Directs the team the flow or which tasks should be done first
* Mentors teammates


#### QA Lead

* Maintains the latest requirements and test cases
* Officiates test plans, regression testing, etc
* Reports to each platforms for its statuses


## Agile Software Development

The overall software development process is divided into iterations, usually 1-2 weeks. And usually at the end of each iterations the teams submit their builds for review. In a daily basis, usually in the morning each of the members of the team announces: What they did, what they are doing, and for any impediments they encounter.


## Pre-Project Phase

The project starts when a client contacts the company or the company makes a software proposal to the client. During this time the client tells to the **PROJECT MANAGER** his visions about the project. During this time, two artifacts are made:

* __Wireframes__ - Usually made using SketchApp. It contains the behavior of the app or the websites.
* __Comps (or compilation)__ - Usually made recently using SketchApp. It contains what the app or the website looks like.

Once both the client and the project manager agrees on the specifications, they go now with the estimation. Usually, the project manager a __PROJECT LEAD__ to make an estimate for the project. Once the wireframes, comps, and estimates are ready, then the __STATEMENT OF WORK__ is signed and the project now starts.

Once the project starts, the project lead and the project manager with the help of the CTO form a team. Most of the time there would be at least 2 developers per platform and the platforms could be: Server, CMS, iOS, and Android. Per platform, there would be a __PLATFORM LEAD__. Also this is the time where the QAs are also drafted. Once the project team is completed, then the first meeting would be conducted called __KICKOFF MEETING__. Where the requirements are presented to the team.


## On-Project Phases

Every phase lasts usually 2-3 weeks. Everyday everyone would meet for around 15mins in the morning to discuss: What they did, what they are doing, and any blockers. And at the end of the phases, everyone submits their builds for review or demo. Rinse and repeat until the project is done.


### Initial Phase

During the early phases of the project normally:

* __Engineering Department__ - Setup project, including CI/CD systems.
* __QA Department__ - Create test cases, [Automation Setup](https://github.com/ISBX-PH/isbx-documentation/wiki/Automation-Setup)

This may include also onboarding new Developers/QAs in their [First Day @ Work](https://github.com/ISBX-PH/isbx-documentation/wiki/First-Day-@-Work)

### Development Phase

The project manager, gives high-level goals for each iterations. And the project lead checks, manages, and coordinates with the different platform teams like Server API, and keeping all of the platforms in the same page. The platform leads will then chop the high-level goals into small bits and pass into the __JUNIOR DEVELOPERS__.


### Git Flow

Typically there are four types of branches:

* `master` - Code that matches the production.
* `develop` - Code that is still under development.
* `feature/` - An individual feature.
* `hotfix/` - Usually bug fixes.

When developing a new feature, the Developers/QAs will branch out from the `develop` branch. And make commits to that separate branch. For its naming conventions, please check: [Naming Conventions](https://github.com/ISBX-PH/isbx-documentation/wiki/Naming-Conventions). Once they are finished with their feature (or bugfix), they'll make a Pull Request to the `develop` branch using this guideline: [Pull Request Checklist](https://github.com/ISBX-PH/isbx-documentation/wiki/Pull-Request-Checklist).

The platform lead will then review their work using this guideline also: [Code Review Guidelines](https://github.com/ISBX-PH/isbx-documentation/wiki/Code-Review-Guidelines) and if the code is ok, then it will be merged. If not, then he'll leave a comment and return it back to the junior developers. Sometimes after a pull request been merged, merge conflict arises, for that use this guide: [Resolving Merge Conflicts](https://github.com/ISBX-PH/isbx-documentation/wiki/Resolving-Merge-Conflicts)