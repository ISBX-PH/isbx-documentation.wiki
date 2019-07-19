# When doing code reviews...


## Step 1: Check if the ticket is valid for Code Review

* Check the Pull Request Guidelines (https://sites.google.com/isbx.com/knowledge-base-v2/workflow/pull-request-checklist?authuser=0)
* Is the ticket on Code Review?
* Is the ticket assigned to you?
* Does it have a PR Link?
* Did the CI passed?

_If fail, reopen._


## Step 2: Check what is supposed to be done

* Check the ticket (and its parent) description for all of the requirements.
* Check the test cases (Test Rail) for the different testing scenarios.

_If fail, reopen._


## Step 3: Do a sanity check

* Run it on an emulator, to check if all requirements and test cases were satisfied.
* Run it on an emulator with varying sizes, to check for any UI distortions.
* Run it on a Samsung Device, to check for any device specific issues.

_If fail, reopen._


## Step 4: Read the code if it conforms to standards

* Check the Unit Test
* Check the formatting
* Check the naming convention
* Check the styling convention
* Check for lint issues
* Check for duplicate codes
* Check for the readability
* Check if it "melts" with the existing code

_If fail, reopen._