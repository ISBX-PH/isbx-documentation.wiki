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


### Change Management

Requirements are divided into smaller requirements to be distributed to the team. To manage all these requirements Jira is used. These requirements are called tickets in Jira, and there are four column where each tickets go through (much like the Kanban System):

* __To Do__. Tickets that are not yet started by is included in the current iteration.
* __Development__. Ticket is currently being worked upon.
* __Code Review__. Work is being reviewed by a senior.
* __QA__. Ticket is ready or currently being tested by the QA.
* __Done__. Ticket is verified to be working.

There's another section where ticket can reside is the backlog. Where these are tickets that are planned to be worked but not yet on the current iteration.