# Validating Submitted Files

In the first stage of evaluating a submission, the framework will iterate through the names of all files in the submission to ensure that the correct files are present. If any required files are missing or forbidden files present, then the framework will stop, award no points and display a message in the results which the student can see.

File checks are contained in the `"files"` property of the rubric or by clicking the "Files" button in the [editor](https://alexv-anderson.github.io/gradescope-autograder-editor/)

## Required Files

If there are files which must have particular names, they should added to this list.

If you are using the editor, items can be added to required list as shown below

<img width="792" height="367" alt="image" src="https://github.com/user-attachments/assets/abd58bf3-1b27-4155-b0d8-7d827da8d206" />

This would result in the following rubric

```json
{
  "files": {
    "required": ["Main.java"]
  }
}
```
