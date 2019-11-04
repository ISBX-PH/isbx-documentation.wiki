# Welcome to the ISBX Documentation Wiki!

## Table of Contents

1. [First Day @ Work](https://github.com/ISBX-PH/isbx-documentation/wiki/First-Day-@-Work)
2. [Code Review Guidelines](https://github.com/ISBX-PH/isbx-documentation/wiki/Code-Review-Guidelines)
3. [Naming Conventions](https://github.com/ISBX-PH/isbx-documentation/wiki/Naming-Conventions)
4. [Pull Request Checklist](https://github.com/ISBX-PH/isbx-documentation/wiki/Pull-Request-Checklist)
5. [Resolving Merge Conflicts](https://github.com/ISBX-PH/isbx-documentation/wiki/Resolving-Merge-Conflicts)
6. [Manual Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/Manual-Testing)
7. [Automation Setup](https://github.com/ISBX-PH/isbx-documentation/wiki/Automation-Setup)
8. [Automation Testing](https://github.com/ISBX-PH/isbx-documentation/wiki/Automation-Testing)
9. [QA End Of Day Report](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-End-Of-Day-Report)


# Software Development Lifecycle


## Project Requirements

The project starts when a client contacts the company or the company makes a software proposal to the client. During this time the client tells to the **PROJECT MANAGER** his visions about the project. During this time, two artifacts are made:

* __Wireframes__ - Usually made using SketchApp. It contains the behavior of the app or the websites.
* __Comps (or compilation)__ - Usually made recently using SketchApp. It contains what the app or the website looks like.

Once both the client and the project manager agrees on the specifications, they go now with the estimation. Usually, the project manager a __PROJECT LEAD__ to make an estimate for the project. Once the wireframes, comps, and estimates are ready, then the __STATEMENT OF WORK__ is signed and the project now starts.

Once the project starts, the project lead and the project manager with the help of the CTO form a team. Most of the time there would be at least 2 developers per platform and the platforms could be: Server, CMS, iOS, and Android. Per platform, there would be a __PLATFORM LEAD__. Also this is the time where the QAs are also drafted. Once the project team is completed, then the first meeting would be conducted called __KICKOFF MEETING__. Where the requirements are presented to the team.


## Initial Phases

During the early phases of the project normally:

* __Engineering Department__ - Setup project, including CI/CD systems.
* __QA Department__ - Create test cases, setup automations, 


## Daily Phases

The project manager, gives high-level goals for each iterations. And the project lead checks, manages, and coordinates with the different platform teams like Server API, and keeping all of the platforms in the same page. The platform leads will then chop the high-level goals into small bits and pass into the __JUNIOR DEVELOPERS__.

The junior developers will work on these small bits of work in separate branches. And once they are finished they'll make a pull request to the main branch. The platform lead will then look into the code and the code is ok, then it will be merged. If not, then he'll leave a comment and return it back to the junior developers. Rinse and repeat.


## Development Phases

Every iteration lasts usually 2-3 weeks. Everyday everyone would meet for around 15mins in the morning to discuss: What they did, what they are doing, and for any blockers. And at the end of the iteration everyone submits their builds for review or demo. Rinse and repeat until the project is done.