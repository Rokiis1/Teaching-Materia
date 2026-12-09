# Level 3

## Table of Contents: Inputs and Outputs Operations

- [Opening and Closing Files](#opening-and-closing-files)
- [File Paths](#file-paths)
- [File Modes](#file-modes)
- [Reading from Files](#reading-from-files)
- [Writing to Files](#writing-to-files)

In **Inputs and Outputs Operations Level 3**, we will learn how to work with **files** to store and retrieve data that remains available after a program finishes running. We will begin by opening and closing files, then explore how **file paths and modes** determine which files we work with and how we access them. We will then practise reading data from files, converting and processing it using familiar Python operations, and writing the results to files for later use.

## Opening and Closing Files

Before a program can read from or write to a file, it must **open** the file. Python provides the built-in `open()` function, which accepts a file path and an optional mode that determines how the file will be used. It returns a **file object** through which the program can work with the file. If no mode is specified, Python opens the file for reading in text mode.

```py
file = open("example.txt")
```

Here, Python looks for `example.txt` in the program's current working directory and assigns the opened file object to `file`. Because the file is opened for reading, it must already exist. If Python cannot find it, `open()` raises `FileNotFoundError`.

After completing its operations, the program should **close** the file using the `close()` method. Closing flushes any buffered output when writing and releases the resources associated with the file. The file object can no longer be used to read or write data once it is closed.

```py
file = open("example.txt")
# Work with the file
file.close()

print(file.closed) # True
```

Although a program can call `close()` manually, an error may interrupt execution before that call is reached. A safer approach is to use the `with` statement with the file object's **context manager**, which ensures that the file is closed when execution leaves the block, including when an error occurs inside it. Suppose `example.txt` contains the text `Hello, Python`.

```py
with open("example.txt") as file:
    content = file.read()
    print(file.closed) # False

print(file.closed) # True
print(content) # Hello, Python
```

The `as file` part assigns the opened file object to `file`, and the indented block contains the operations performed while it is open. The `read()` method retrieves the file's contents as a string and assigns them to `content`. When the block ends, Python closes the file automatically, but the string stored in `content` remains available.

!!! tip "Opening Files Safely"
    Prefer `with open(...) as file` for ordinary file operations. It handles closing automatically, so a separate `close()` call is unnecessary.

The examples so far use only a filename. The next section introduces **file paths**, which tell Python where to find or create a file.

## File Paths

A **file path** identifies the location of a file on the system. The first argument passed to `open()` is a path, even when it contains only a filename such as `"data.txt"`. A path can be relative or absolute, depending on how it identifies that location.

A **relative path** starts from the program's **current working directory**. For example, `"data.txt"` refers to a file in that directory, while `"files/data.txt"` refers to a file inside its `files` subdirectory. Suppose that file contains the text `Hello, Python`.

```py
with open("files/data.txt") as file:
    content = file.read()

print(content) # Hello, Python
```

Python looks for the `files` directory inside the current working directory and attempts to open `data.txt` within it. If the file cannot be found, `open()` raises `FileNotFoundError`.

!!! note "Current Working Directory"

    The current working directory is not necessarily the directory containing the Python script. Running the same script from a different working directory can change which file a relative path refers to.

An **absolute path** identifies a location from the root of a file system and does not depend on the current working directory. On Windows, an absolute path can include a drive letter and backslashes separating the directories.

```py
with open(r"C:\Users\Name\Documents\data.txt") as file:
    content = file.read()
```

The `r` prefix creates a **raw string**, allowing the backslashes in this path to be written without doubling them. In an ordinary Python string, backslashes can begin escape sequences, so the same path can be written as `"C:\\Users\\Name\\Documents\\data.txt"`. On Linux, an absolute path begins with `/`.

```py
with open("/home/user/data.txt") as file:
    content = file.read()
```

Relative paths are useful for files organized within a project, provided the program uses the expected working directory. Absolute paths identify a location independently of that directory, but may need to change when the program runs on another computer. Once the path identifies which file to open, the **file mode** determines how Python can use it.

## File Modes

A **file mode** determines how Python opens a file and which operations are allowed. It is supplied as the second argument to `open()`. Some modes require an existing file, while others can create a file or remove its current contents.

The `"r"` mode opens an existing file for **reading**. It is the default mode, so omitting it has the same effect. If the file does not exist, Python raises `FileNotFoundError`. Suppose `data.txt` contains the text `Original content`.

```py
with open("data.txt", "r") as file:
    content = file.read()

print(content) # Original content
```

The `"w"` mode opens a file for **writing**. It creates the file if it does not exist or truncates an existing file to zero length when it is opened.

```py
with open("data.txt", "w") as file:
    file.write("New content")

# Contents of data.txt
# New content
```

!!! warning "Write Mode Removes Existing Content"

    Opening an existing file with `"w"` removes its contents immediately, even if the program never calls `write()`. Use this mode only when replacing the contents is intended.

The `"a"` mode opens a file for **appending**. New data is written at the end without removing existing content, and Python creates the file if it does not exist. Running the following example after the previous one adds a newline followed by `Additional content`.

```py
with open("data.txt", "a") as file:
    file.write("\nAdditional content")

# Contents of data.txt
# New content
# Additional content
```

The `"x"` mode opens a file for **exclusive creation**. It creates a new file but raises `FileExistsError` if the path already exists, helping prevent accidental overwriting.

```py
with open("new_data.txt", "x") as file:
    file.write("Created a new file")

# Contents of new_data.txt
# Created a new file
```

Adding `+` to a mode allows both **reading and writing** while preserving the original mode's behavior. For example, `"r+"` opens an existing file for both operations without truncating it, `"w+"` still truncates an existing file, and `"a+"` still writes new data at the end.

```py
with open("data.txt", "r+") as file:
    content = file.read()
    file.write("\nMore content")

# Contents of data.txt after the preceding examples
# New content
# Additional content
# More content
```

Here, `read()` moves the file position to the end, so the subsequent `write()` adds text there. Unlike append mode, `"r+"` does not require writes to occur at the end of the file.

The next section explores how to use **file reading methods** to retrieve a file's contents.

## Reading from Files

Once a text file has been opened for **reading**, the program can retrieve its contents as strings using several methods, depending on whether it needs the entire contents, a specific number of characters, or individual lines. The following examples use a file named `scores.txt`, where the first line contains the number of students, followed by one name and score for each student. Each line ends with a newline character.

```text
3
Jonas 85
Matas 72
Ieva 94
```

The **`read()` method** returns the remaining contents of a file as a single string, including its newline characters. When called immediately after opening the file, it reads the entire file and stores the retrieved text in a string that remains available after the `with` block closes the file.

```py
with open("scores.txt", "r") as file:
    content = file.read()

print(content, end="")
# 3
# Jonas 85
# Matas 72
# Ieva 94
```

The output preserves the line breaks stored in the file, and since the final line already ends with a newline, `end=""` prevents `print()` from adding another one. The `read()` method can also accept a number that limits how many characters are returned. Each reading operation advances the file's **current position**, allowing subsequent operations to continue from where the previous one stopped. The **`readline()` method** follows the same principle but retrieves the remaining characters of the current line, including its ending newline if one is present.

```py
with open("scores.txt", "r") as file:
    count_text = file.readline()
    name = file.read(5)
    score_text = file.readline()

print(count_text.strip()) # 3
print(name) # Jonas
print(score_text.strip()) # 85
```

The first call retrieves the student count, the second reads the five characters in `Jonas`, and the third retrieves the remainder of that student's line. Both `read()` and `readline()` return an empty string when there is nothing left to read.

When a file begins with a **record count**, the program can retrieve that value separately using `readline()` and convert it into an integer before reading the remaining records. The **`readlines()` method** is particularly useful in this situation because it retrieves all the remaining lines as a list of strings.

```py
with open("scores.txt", "r") as file:
    student_count = int(file.readline())
    students = file.readlines()

print(student_count) # 3
print(students) # ['Jonas 85\n', 'Matas 72\n', 'Ieva 94\n']
print(students[0].strip()) # Jonas 85
```

The `int()` function accepts surrounding whitespace, allowing the count to be converted directly even though its line ends with `\n`. However, the retrieved student records remain strings containing their original line endings. When these line endings are not needed, the program can combine `read()` with `splitlines()` to retrieve cleaner records and place the entire reading operation inside a function that accepts a file path and returns both the student count and records.

```py
def read_students(path):
    with open(path, "r") as file:
        student_count = int(file.readline())
        students = file.read().splitlines()

    return student_count, students


student_count, students = read_students("scores.txt")

print(f"Student count: {student_count}") # Student count: 3
print(students) # ['Jonas 85', 'Matas 72', 'Ieva 94']

summary = ", ".join(students)

print(f"Students: {summary}") # Students: Jonas 85, Matas 72, Ieva 94
```

Unlike `readlines()`, `splitlines()` removes the line endings, allowing the retrieved records to be combined directly using `join()` and displayed using formatted strings. Since `read_students()` returns both the declared count and the records, the program can reuse these values without opening the file again. For example, a **condition** can compare the declared count with the actual number of retrieved records.

```py
if len(students) == student_count:
    print("Student count matches")
else:
    print("Student count does not match")

# Student count matches
```

This comparison checks whether the declared count matches the number of retrieved records, but it does not validate the contents of individual records or prevent further processing. The following examples assume that the file contains valid student records and at least one student.

Each retrieved record contains a name and a score as a single string. To work with these values separately, the program can define functions that use `split()` to extract the corresponding fields and convert the score into an integer. The extracted values can then be used independently in text operations, calculations, and conditions.

```py
def get_name(student):
    fields = student.split()
    return fields[0]


def get_score(student):
    fields = student.split()
    return int(fields[1])


name = get_name(students[0])
score = get_score(students[0])

print(f"Name: {name}") # Name: Jonas
print(f"Score: {score}") # Score: 85

if score >= 80:
    print(f"{name} passed")
else:
    print(f"{name} did not pass")

# Jonas passed
```

While these functions can extract values from an individual record, they can also be reused inside a **loop** to process all retrieved records. Collecting names and numeric scores into separate lists allows the program to work with each type of information independently.

```py
names = []
scores = []

for student in students:
    names.append(get_name(student))
    scores.append(get_score(student))

print(names) # ['Jonas', 'Matas', 'Ieva']
print(scores) # [85, 72, 94]
```

Since the collected scores are integers, the program can calculate the total, average, highest, and lowest scores using previously introduced functions and arithmetic operations. The calculated values can then be displayed using formatted strings without changing their original data types.

```py
total = sum(scores)
average = total / len(scores)
highest = max(scores)
lowest = min(scores)

print(f"Total: {total}") # Total: 251
print(f"Average: {average:.2f}") # Average: 83.67
print(f"Highest: {highest}") # Highest: 94
print(f"Lowest: {lowest}") # Lowest: 72
```

Formatted strings are useful for displaying individual values, while `join()` allows multiple strings to be combined into a single sequence. Since `join()` requires strings, the numeric scores must first be converted using `str()` and collected into a separate list.

```py
score_texts = []

for score in scores:
    score_texts.append(str(score))

print(f"Names: {', '.join(names)}")
# Names: Jonas, Matas, Ieva

print(f"Scores: {', '.join(score_texts)}")
# Scores: 85, 72, 94
```

Collecting the string representations separately preserves the original numeric scores for further calculations and comparisons. The program can also **sort complete student records** by reusing the previously defined functions as sorting keys, keeping each student's name connected to the corresponding score while allowing the records to be arranged by either field.

```py
students.sort(key=get_score, reverse=True)

print(students) # ['Ieva 94', 'Jonas 85', 'Matas 72']
print(f"Best student: {students[0]}") # Best student: Ieva 94

students.sort(key=get_name, reverse=True)

print(students) # ['Matas 72', 'Jonas 85', 'Ieva 94']
```

The `key` argument determines which value is used for comparison, while `reverse=True` arranges the records in descending order. Sorting by score places the highest scoring student first, allowing that record to be retrieved directly from the first element, while sorting by name rearranges the same records in reverse alphabetical order. Both operations modify the list in memory without changing the contents of `scores.txt`.

These examples demonstrate how file reading can be combined with previously learned Python concepts to extract and convert values, check conditions, process records, perform calculations, and arrange results. The next section explores **writing to files**, allowing programs to preserve the processed data for later use.

## Writing to Files

**Writing to a file** allows a program to save data for later use. After opening a text file in a mode that permits writing, the program can use the `write()` method to store a string in it. Opening a file in `"w"` mode creates it if it does not exist or removes its existing contents before writing begins. The following examples use `results.txt` to store student records and processing results.

```py
with open("results.txt", "w") as file:
    file.write("Student results")

# Contents of results.txt
# Student results
```

Unlike `print()`, the **`write()` method does not automatically add a newline** after the text. Multiple calls write their strings consecutively, so newline characters must be included explicitly when the text should appear on separate lines.

```py
with open("results.txt", "w") as file:
    file.write("Student results\n")
    file.write("Name Score\n")

# Contents of results.txt
# Student results
# Name Score
```

Opening the file again in `"w"` mode replaces its previous contents, whereas **append mode**, represented by `"a"`, allows the program to add information at the end of the file without removing existing data. Since `write()` accepts a string, values of different data types must be represented as text before they can be stored. Formatted strings provide a convenient way to combine these values and include the necessary newline characters.

```py
name = "Jonas"
score = 85

with open("results.txt", "a") as file:
    file.write(f"{name} {score}\n")

# Contents of results.txt
# Student results
# Name Score
# Jonas 85
```

The formatted string combines the student's name and the textual representation of the score into a single line without changing the original integer value stored in `score`. Since append mode does not automatically insert a newline before writing, the existing content must end with a newline when the new record should appear on a separate line.

When several strings need to be written together, Python provides the **`writelines()` method**, which accepts an iterable of strings, such as a list. Unlike `write()`, which accepts a single string, `writelines()` can receive a collection of strings directly, although neither method automatically inserts spaces or newline characters between the strings.

```py
records = ["Matas 72\n", "Ieva 94\n"]

with open("results.txt", "a") as file:
    file.writelines(records)

# Contents of results.txt
# Student results
# Name Score
# Jonas 85
# Matas 72
# Ieva 94
```

While `writelines()` is useful when the program already has a collection of complete lines, `write()` can be combined with `join()` to prepare a single string containing multiple records. Similar to the `read_students()` function introduced in the previous section, the writing operation can be placed inside a function that accepts a file path, a list of student records, and a file mode.

```py
def write_students(path, students, mode="w"):
    content = "\n".join(students)

    with open(path, mode) as file:
        file.write(f"{len(students)}\n")
        file.write(f"{content}\n")


student_count, students = read_students("scores.txt")

write_students("results.txt", students)

# Contents of results.txt
# 3
# Jonas 85
# Matas 72
# Ieva 94
```

The `write_students()` function calculates the student count from the supplied list and uses `join()` to insert newline characters between the records, while the formatted strings prepare the count and records for writing. The `mode` parameter allows the calling code to choose whether the records replace existing contents or are appended to them, with `"w"` being used by default. The function assumes that the supplied list contains at least one record and that its elements do not already contain line endings.

Since the program has retrieved both the declared student count and the records using `read_students()`, it can reuse these values to perform additional processing without opening the input file again. A **condition**, for example, can compare the declared count with the number of retrieved records and determine which message should be appended to `results.txt`.

```py
if len(students) == student_count:
    message = "Student count matches"
else:
    message = "Student count does not match"

with open("results.txt", "a") as file:
    file.write(f"{message}\n")

# Appended content
# Student count matches
```

Preparing the message before opening the file separates the decision from the writing operation. Although the condition reports whether the declared count matches the number of retrieved records, it does not validate individual records or prevent further processing. The following examples assume that the retrieved student records are valid.

In addition to saving retrieved data, the program can **modify existing records before writing them**. For example, it can add another student using `append()` and reuse the previously defined `get_name()` and `get_score()` functions to extract an existing student's values, increase the score, and construct a replacement record using a formatted string.

```py
students.append("Lukas 88")

name = get_name(students[0])
score = get_score(students[0])

score += 5
students[0] = f"{name} {score}"

with open("results.txt", "a") as file:
    file.write("\nUpdated student records\n")

write_students("results.txt", students, "a")

# Appended content
#
# Updated student records
# 4
# Jonas 90
# Matas 72
# Ieva 94
# Lukas 88
```

The list now contains four student records, including the newly added student and the modified score. Since `write_students()` calculates the count from the supplied list, the saved count automatically reflects the number of updated records. The original `scores.txt` file remains unchanged, while subsequent operations continue working with the updated values in memory.

The extracted name and modified score can also be used in a condition to determine whether the student's updated score meets a chosen minimum requirement. Rather than displaying the corresponding message using `print()`, the program can prepare it as a formatted string and append it to the results file.

```py
if score >= 80:
    message = f"{name} passed"
else:
    message = f"{name} did not pass"

with open("results.txt", "a") as file:
    file.write(f"{message}\n")

# Appended content
# Jonas passed
```

When the program needs to process all updated student records, it can use a **loop** to collect names, numeric scores, and their string representations into separate lists. Collecting these values during the same operation allows the program to prepare text for writing while retaining numeric values for subsequent calculations.

```py
names = []
scores = []
score_texts = []

for student in students:
    name = get_name(student)
    score = get_score(student)

    names.append(name)
    scores.append(score)
    score_texts.append(str(score))

with open("results.txt", "a") as file:
    file.write(f"\nNames\n{', '.join(names)}\n")
    file.write(f"\nScores\n{', '.join(score_texts)}\n")

# Appended content
#
# Names
# Jonas, Matas, Ieva, Lukas
#
# Scores
# 90, 72, 94, 88
```

The `names` and `score_texts` lists contain strings that can be combined using `join()`, while the original `scores` list continues to contain integers. Keeping these representations separate allows the program to calculate the total, average, highest, and lowest scores using numeric values before preparing their textual representations for writing. A condition can also determine whether the calculated average meets a chosen minimum, allowing the calculated values and the corresponding message to be saved together.

```py
total = sum(scores)
average = total / len(scores)
highest = max(scores)
lowest = min(scores)

if average >= 80:
    message = "Average meets the minimum"
else:
    message = "Average is below the minimum"

with open("results.txt", "a") as file:
    file.write(f"\nTotal: {total}\n")
    file.write(f"Average: {average:.2f}\n")
    file.write(f"Highest: {highest}\n")
    file.write(f"Lowest: {lowest}\n")
    file.write(f"{message}\n")

# Appended content
#
# Total: 344
# Average: 86.00
# Highest: 94
# Lowest: 72
# Average meets the minimum
```

The calculations reflect the updated student records, while the formatted strings prepare their results for writing without changing the underlying numeric values. The `.2f` format specification represents the average with two decimal places. As in the reading section, the average, highest, and lowest score calculations require a nonempty score list.

The program can also **sort complete student records before writing them** by reusing the previously defined `get_score()` and `get_name()` functions as sorting keys. Since the records have already been updated, both sorting operations work with the current student names and scores, while `write_students()` allows each arrangement to be saved without repeating the record writing operation.

```py
students.sort(key=get_score, reverse=True)

with open("results.txt", "a") as file:
    file.write("\nRanked students\n")

write_students("results.txt", students, "a")

with open("results.txt", "a") as file:
    file.write(f"\nBest student\n{students[0]}\n")

students.sort(key=get_name, reverse=True)

with open("results.txt", "a") as file:
    file.write("\nReverse alphabetical order\n")

write_students("results.txt", students, "a")

# Appended content
#
# Ranked students
# 4
# Ieva 94
# Jonas 90
# Lukas 88
# Matas 72
#
# Best student
# Ieva 94
#
# Reverse alphabetical order
# 4
# Matas 72
# Lukas 88
# Jonas 90
# Ieva 94
```

The first sorting operation arranges the records from the highest score to the lowest, allowing the highest scoring student to be retrieved directly from the first element, while the second arranges the same records in reverse alphabetical order. Each arrangement is saved before the list is rearranged again, demonstrating how append mode preserves previously written results even when the underlying data changes in memory.

Together, file reading and writing allow programs to retrieve existing data, extract and convert values, apply conditions, modify records, perform calculations, arrange results, and preserve the processed data. Reusable functions such as `read_students()` and `write_students()` separate file operations from data processing, making these operations easier to organize and reuse across different tasks.

In [Inputs and Outputs Operations Level 4](../4_level/4_level_input_output_operations.md), we will build on these skills by exploring text and binary files, encoding and decoding, and structured data formats such as JSON.
