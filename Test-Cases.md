# Running a Test

The framework is designed to collect the output of an application and evaluate it line-by-line. When executing a test case, the framework passes through three stages:

1. Execute any setup commands
1. Execute the test command
1. Compare test command output to criteria
1. Execute any teardown commands