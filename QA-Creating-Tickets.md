# Creating Tickets

In this page:
1. [Identify Project](#1-Identify-Project)
2. [Identify Ticket Type](#2-Identify-Ticket-Type)
3. [Give the Summary](#3-Give-the-Summary)
4. [Identify Level of Priority](#4-Identify-Level-of-Priority)
5. [Indicate Environment](#5-Indicate-Environment)
6. [Give the Description](#6-Give-the-Description)
7. [Other fields that can be included in the ticket](#7-Other-fields-that-can-be-included-in-the-ticket)
8. [Check Test Cases](#8-Check-Test-Cases)
* [Additional tips when reporting a bug](#Additional-tips-when-reporting-a-bug)

---

## 1. Identify Project
* Make sure that the selected project in your ticket is correct.

## 2. Identify Ticket Type
* Task
* Sub-Task
* Feature
* Epic
* Enhancement
* Bug
* Story 

_[Click](https://github.com/ISBX-PH/isbx-documentation/wiki/QA-Ticket-Type-and-Priority-Level) for more details_

## 3. Give the Summary
* The short summary of a bug is the most accessible way of figuring out what the reported issue is. 
* Must be short and must describe the issue in a few keywords.
* Avoid using ambiguous words like “broken” or “not working.”
* Specifically mention how something is not working.
* A well-written title/summary can often be sufficient for the bug to be fixed.
* Include the component in the beginning of your ticket summary
     * i.e “Android | Login | Incorrect error message”

## 4. Identify Level of Priority
* An issue has a priority level which indicates its importance
     * Blocker
     * Critical
     * Major
     * Minor
     * Trivial

_[Click](https://github.com/ISBX-PH/isbx-documentation/wiki/Ticket-Type-and-Priority-Level) for more details_

## 5. Indicate Environment
* List the operating system or browser you are using, and if applicable, which version of software and hardware you are using.
* If you are able to, help out the developer by testing on multiple environments to see if the bug is present in multiple environments or not.

## 6. Give the Description
* If you need to elaborate the summary, include a short narrative description
* Include Precondition (if applicable)
     * A condition that must be fulfilled before other things can happen or be done.
* Steps to Replicate/Reproduce
     * Listing step by step how to reproduce the bug, usually, makes everything else clear and can make it more obvious what environment you are using, what you expect to happen, and what is actually happening.
     * Each step should be documented so that anyone can clearly reproduce the bug you have.
* Actual Result/Behavior
     * Actual result is the output when you check out the software in real time.
     * This is the meat of the bug report and often the only thing that people write when they report a bug.
* Expected Result/Behavior
     * Expected result is the correct result you are expecting based on the requirement.
* Evidence or Demonstration of the Bug
     * Could be screenshot or screen recording of the bug.
     * It shows a clear picture for the developer to see what is going on.

## 7. Other fields that can be included in the ticket
* Epic Link
* Story Points
* Due Date
* Assignee
* Affects Versions
* Fix Versions
* Estimates
* Linked Issues (_[Click](https://github.com/ISBX-PH/isbx-documentation/wiki/Ticket-Type-and-Priority-Level) for more details_)
* Issue
     * Related issue based on “Linked Issues”
* Sprint

## 8. Check Test Cases
* Update or create and link the test cases related to the created ticket.

## Additional tips when reporting a bug
* Look for an existing bug report before reporting the bug.
* Proofread any bug report before you submit it. Incorrect grammar or wording can be very confusing and discouraging.
* Provide as much relevant info as you can. This can include error logs and URLs.
* Look for an existing bug report before reporting the bug.
* Be as specific and concise as possible (without leaving out relevant details).
* Test in multiple environments if you expect it to be an environment-specific issue.
* Look for an existing bug report before reporting the bug.
* Avoid opinions. Unless you are submitting a feature request, you should stick to the facts and leave out how you would make the software if you were the developer.
* Look for an existing bug report before reporting the bug. Seeing duplicate bug reports can be as annoying for a developer or product manager as it is to see duplicate bullet points in this list.

---

Source/s:
* [Ticket Type and Priority](https://isbxcorp.atlassian.net/secure/ShowConstantsHelp.jspa?decorator=popup#IssueTypes)
* [Ticket Summary](https://testerwork.com/testing-guides/bug-reporting-guidelines-2/)
* [Creating Ticket](https://www.lucidchart.com/blog/how-to-write-an-effective-bug-report-that-actually-gets-resolved-and-why-everyone-should)

