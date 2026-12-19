#FILE_HANDLING

--> File Handling allows us to read, write, and modify files in Python.
--> Python provides built-in functions like open(), read(), write(), and close() for file operations.

* Opening a File in Python
--> Use the open() function to open a file.

--> Syntax:

file = open("filename.txt", "mode")

** Modes in File Handling:

Mode  |    Description

"r" -->  Read mode (default)

"w" -->  Write mode (overwrites existing content)

"a" -->  Append mode (adds content without deleting existing data)

"x" -->  Create mode (creates a new file, gives error if file exists)

"b" -->  Binary mode (for non-text files like images)

"t" -->  Text mode (default, used with "r", "w", "a")

** Summary
-> open("file.txt", "r") → Opens file in read mode.

-> open("file.txt", "w") → Opens file in write mode (deletes existing data).

-> open("file.txt", "a") → Opens file in append mode (adds data).

-> read(), readline(), readlines() → Reads file content.

-> Use with open() for better file handling.
