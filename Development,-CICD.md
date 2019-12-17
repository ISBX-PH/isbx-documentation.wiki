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