In this page:
* [Ticket Testing](#Ticket-Testing)
* [Closing the Ticket](#Closing-the-Ticket)
* [Reopening the Ticket](#Reopening-the-Ticket)

---
# Ticket Testing
Tickets can be any of the following when the ticket is ready for testing:
1. Assigned to the QA - If this is the case, proceed to the flowchart
2. Left Unassigned under “QA Column” - If this is the case, assign the ticket
to yourself first then proceed to the flowchart

![Ticket Testing Flowchart](https://github.com/ISBX-PH/isbx-documentation/blob/master/TicketTesting.png?raw=true)

---
## Closing the Ticket
### When should we close a ticket:
* When there are test cases linked that will cover the ticket requirements or acceptance criteria
* When the requirements or acceptance criteria has been met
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
    
---
## Reopening the Ticket
### When should we reopen a ticket:
* When the requirements or acceptance criteria has not been met; or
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
* After adding a comment to the ticket reopen and reassign the ticket to the developer who fixed the ticket. _Note: Usually, the developer will add a comment of their PR link in the ticket, but if there's no comment you can check the history of the ticket to see who is the assignee while it is under development._
    