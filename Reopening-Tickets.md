# When should we reopen a ticket:
* When the requirements or acceptance criteria has not been met; or
* When the UI does not match with the comps; or
* When there is/are regression issue/s that greatly affect the functionality of the fix in the ticket.

# What should be done in the ticket before reopening:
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
    