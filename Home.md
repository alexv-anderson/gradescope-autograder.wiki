# Gradecope Autograder Framework

This framework is designed to be able to quickly create standardized Gradescope Autograders

## Usage

Take a copy of `grader.py` and `run_autograder` from the repository for your autograder. The contents of the autograder ZIP file should be:

- `setup.sh`
- `run_autograder`
- `grader.py`
- `rubric.json`
- `<input_file_1>`
- `<support_file_1>`

where `rubric.json` is made using the [editor](https://alexv-anderson.github.io/gradescope-autograder-editor/) or by hand along with any other input or supporting files which are needed to evaluate a student's submission.

## Structure

This grader framework processes assignments in the following stages

- File Checks
- Content Checks
- Compile
- Test Cases

What happens in each stage is described in the framework's rubric which is a JSON file.

Each of the steps can be modified in its own section of the [editor](https://alexv-anderson.github.io/gradescope-autograder-editor/).

### 1st Stage: File Checks

An optional stage where the framework can validate the name of files in the submission and copy in support files which are provided by the instructor.

Examples:
- Ensure that file-naming conventions are followed
- Ensure that student's don't upload their own copy of a instructor supplied file
- Copy in a large data file to be processed.

### 2nd Stage: Content Checks

If you want to ensure that students are not using advanced techniques or libraries, then you can add regular expressions to check for indicators of those forbidden features. Here is an example of ensuring that students only use Java's `Scanner` class but not other portions of the standard library before they have been introduced

<img width="478" height="451" alt="image" src="https://github.com/user-attachments/assets/5c027b8b-e940-424f-a522-2105cdb377ee" />

This results in the following rubric

```json
{
  "content" {
    "forbidden": {
      "patterns": ["import"],
      "exceptions": ["import\\s*java.util.Scanner"]
    }
  }
}
```
### Compile

If you are working with a compiled language, then the framework allows you to specify the shell command necessary to compile/build the application and award points for successfully passing the compiler's checks.

### Test Cases

The contents sent to standard out from the student's submission are collected and compared to the output expected.
