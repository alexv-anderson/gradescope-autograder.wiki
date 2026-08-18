## Preventing Unwanted Files

You can list regular expressions for files which are not allowed in a student's submission. These regular expressions can be added in the "Forbidden" table in the [editor](https://alexv-anderson.github.io/gradescope-autograder-editor/). Notice that exceptions can also be listed. 

<img width="389" height="336" alt="image" src="https://github.com/user-attachments/assets/95c8ff10-ea2c-49c3-8764-df436f5bb824" />

For this submission, all Python files are forbidden except for a `etl.py`

This would result in the following rubric

```json
{
  "files": {
    "forbidden": {
      "patterns": [".py"],
      "exceptions": ["etl.py"]
    }
  }
}
```