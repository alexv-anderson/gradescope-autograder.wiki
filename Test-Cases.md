# Running a Test

The framework is designed to collect the output of an application and evaluate it line-by-line. When executing a test case, the framework passes through three stages:

1. Execute any setup commands
1. Execute the test command
1. Compare test command output to criteria
1. Execute any teardown commands

## General Test Case Settings

All test cases must have a name and a command. The application run by the command requires input, then that will be streamed from the file path listed in the settings. The final general setting is the number of points which meeting the test's criteria is worth.

## Test Case Events

It is possible to execute any number of shell commands before or after the test case's command by adding to the event list.

## Standard Output Criteria

The framework streams the input from a separate file which means that output lines which typically end with input from the user will not have a new line character which increases the difficulty of automatically evaluating output. As a result, when the criteria use the checkbox to indicate if the line needs special handing due to expected user input.

Here is an example of a test case where students must double the input provided

<img width="1388" height="820" alt="image" src="https://github.com/user-attachments/assets/b4b3d391-f83f-45e5-a84f-f409ccb45e6a" />
