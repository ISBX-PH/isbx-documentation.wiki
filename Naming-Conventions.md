## Branch Naming Convention

### Format:

    <feature/hotfix>/<issue#>-<description>

Here are some examples:

    feature/RIPPLE-123-login-api-integration
    hotfix/RIPPLE-321-login-crash-fix

### Prefix:
All git branch names should only start either:

    feature/
    hotfix/

There should be no other names like "improv", "bugfix", or nothing. Also, it should be on all lowercase and there should be a slash at the end.

### Issue Number:
It should be on all upper case and should be divided with a slash. It should not be:

    ripple-123
    Ripple-123
    Ripple_123

### Description:
As much as possible it should not exceed three words. It should not be like:

    fixed-crash-that-caused-from-a-malformed-json-response


## Commit Naming Convention

### Format:

    <issue#>: <description>

### Example:

    RIPPLE-123: Fixed the header

### Issue Number:
It should be all caps and should be divided with a colon. It should not be:

    Ripple-123: Fixed the header
    RIPPLE_123: Fixed the header
    ripple-123: Fixed the header
    RIPPLE-123 - Fixed the header
    RIPPLE-123 Fixed the header