# Gradecope Autograder Framework

This grader framework processes assignments in the following stages

- File Checks
- Content Checks
- Compile
- Test Cases

What happens in each stage is described in the framework's rubric which is a JSON file.

Each of the steps can be modified in its own section of the [editor](https://alexv-anderson.github.io/gradescope-autograder-editor/).

## File Checks

An optional stage where the framework can validate the name of files in the submission and copy in support files which are provided by the instructor.

Examples:
- Ensure that file-naming conventions are followed
- Ensure that student's don't upload their own copy of a instructor supplied file
- Copy in a large data file to be processed.

## Content Checks

An optional stage in which the framework will check to see if the content of any line of the student's files match a forbidden pattern.

## Compile

An optional stage where source code can be compiled before test cases are run.

## Test Cases

The contents sent to standard out from the student's submission are collected and compared to the output expected.
