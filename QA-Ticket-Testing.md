# Ticket Testing

In this page:
* [Grabbing Available Tickets](#Grabbing-Available-Tickets)
* [Before Testing The Tickets](#Before-Testing-The--Tickets)
* [Reopening the Ticket](#Reopening-the-Ticket)
* [Updating The Status (Closed or Done)](#Updating-the-Status-Closed-or-Done)
   * [When should we close a ticket](#When-should-we-close-a-ticket)
   * [What should be done in the ticket before closing](#What-should-be-done-in-the-ticket-before-closing)
* [Updating The Status (Reopened)](#Updating-the-Status-Reopened)

---
## Grab Available Tickets
Tickets can be any of the following when the ticket is ready for testing:
1. Assigned to the QA - If this is the case, proceed to the flowchart
2. Left Unassigned under “QA Column” - If this is the case, assign the ticket
to yourself first then proceed to the flowchart

![Ticket Testing Flowchart](https://github.com/ISBX-PH/isbx-documentation/blob/master/TicketTesting.png?raw=true)

## Before Testing The Tickets
* Make sure you have the latest build or version
   * Usually, the developer will add a comment on the ticket specifying which build or version number the fix for that ticket is included.
* Make sure you are in the correct environment and settings
   * If the ticket is device, version or browser specific, make sure that you are using what is needed before proceeding.
   * There are times that additional settings, like location and display (dark mode and light mode) are needed. 
* Double check test cases
  * Before testing, check if there are linked test cases. If there are none, make sure to link and update those that are related. 

## Testing The Tickets
* Check the Acceptance Criteria or the Steps to Replicate
* See if there are attached screenshots or screen recording. You can use them to make the issue more clear to test. 
* If the ticket is a new feature, compare the actual UI to the expected UI (usually comps) attached. Make sure that they will match. 
* If you have a clarification, ask questions. Do not assume something that your are not sure of. 
* Test the ticket using the acceptance criteria or steps to replicate, and follow the steps in the test cases also. Make sure the expected results or criteria are met. 
* Do a quick test on the surrounding features to make sure that there are no regressions introduced.
* As much as possible, test using different devices or browsers (specially when testing a marketing site)

## Updating The Status (Closed or Done)
### When should we close a ticket:
* When there are test cases linked that will cover the ticket requirements or acceptance criteria
* When the requirements, acceptance criteria, or expected results in the test cases have been met
* When the UI matches the comps

### What should be done in the ticket before closing:
* Aside from the linked test cases, we should also add a comment. The comment is recommended to answer the following:
     * What has been tested in the ticket? This can be summarized.
     * Is the fix working fine?
     * If there are regression issues from this ticket that are addressed in separate ticket/s:
          * What are the issues?
          * What are the ticket numbers?
     * What are the devices/platforms used in testing?
     * What is the build number or version number?
* After adding a comment to the ticket, depending on the process followed by the project, you could either:
     * Reassign the ticket to your Project Manager or Team Lead; or
     * Add a new comment specifying that the ticket is ready for automation test and then either:
          * Leave the ticket assigned to you and work on the automation; or
          * Reassign the ticket to the assigned person that will work on the automation; or
     * Move the ticket from QA column to Done and then either:
          * Leave the ticket assigned to you; or
          * Change the ticket assignee to unassigned
    
## Updating The Status (Reopened)
### When should we reopen a ticket:
* When the requirements, acceptance criteria or the expected results in the test cases have not been met; or
* When the UI does not match with the comps; or
* When there is/are regression issue/s that greatly affect the functionality of the fix in the ticket.

### What should be done in the ticket before reopening:
* Aside from the linked test cases, we should also add a comment. The comment is recommended to answer the following:
     * What has been tested in the ticket that are working? This can be summarized.
     * What are not?
          * How can we replicate it?
          * What are the expected and actual results?
          * Do you have a screenshot or screen recording to better visualize the issue?
          * Is the issue account/device specific?
          * Is the issue consistently replicable?
               * Yes
               * No (Intermittent) - can be replicated sometimes, hard to replicate or extremely hard to replicate
     * What are the devices/platforms used in testing (both working and not working)?
     * What is the build number or version number?

* After adding a comment to the ticket reopen and reassign the ticket to the developer who last fixed the ticket. _Note: Usually, the developer will add a comment of their PR link in the ticket, but if there's no comment you can check the history of the ticket to see who is the assignee while it is under development._
    