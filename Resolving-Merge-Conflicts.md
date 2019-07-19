_Requirements: Solid understanding of git, specifically via the CLI._

Given the number of developers that may be working on a project, it may be common to run into merge conflicts and being able to properly handle and resolve conflicts is a huge part of developing as part of a team.


**STEP #0: Why did this merge conflict happen?**

Most merge are the result of people working the same file. If you are doing small commits, these conflicts are usually easy to resolve. It becomes very clear which one if not both changes need to stay in the code base. HOWEVER, you may run into situations where it is not so clear how to resolve this. Best practice is to reach out to the developer who's code you are conflicting with and understand what they were trying to do.

It's important to understand the context because you don't want to inadvertently resolve the conflict, but then revert someone else's work which may be a critical fix.


**STEP #1: Update the "develop" branch**

    git checkout develop
    git pull


**STEP #2: Go to you branch**

    git checkout <branch>


**STEP #3: Update your branch**

    git pull origin <branch>


**STEP #4: Do the merge**

    git merge develop


**STEP #5: Fix merge issues**

    git mergetool

> At this point, many developers find that their IDE helps a lot with fixing merge issues. If you are using VSCode, then simply locate the files with the merge conflicts. VSCode will allow you to handle/manage conflicts very nicely.


**STEP #6: Commit to conclude**

    git commit


**STEP #7: Push up the changes**

    git push origin <branch>