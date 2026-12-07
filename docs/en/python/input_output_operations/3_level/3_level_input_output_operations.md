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

Once a text file has been opened for **reading**, the program can retrieve its contents as strings. Python provides several ways to read text, depending on whether the program needs the entire contents, a specific number of characters, or individual lines. The following examples use a file named `scores.txt`. Its first line contains the number of students, followed by one name and score for each student. Each line ends with a newline character.

```text
3
Jonas 85
Matas 72
Ieva 94
```

The `read()` method returns the remaining contents of a file as a single string, including its newline characters. When called immediately after opening the file, it reads the entire file. The string remains available after the `with` block closes the file.

```py
with open("scores.txt", "r") as file:
    content = file.read()

print(content, end="")
# 3
# Jonas 85
# Matas 72
# Ieva 94
```

The output preserves the line breaks stored in the file. Since the final line already ends with a newline, `end=""` prevents `print()` from adding another newline and leaving an extra blank line.

The `read()` method can also accept a number that limits how many characters are returned. Each reading operation advances the file's **current position**, so the next operation continues from where the previous one stopped. The `readline()` method reads from that position to the end of the current line, including its ending newline if one is present.

```py
with open("scores.txt", "r") as file:
    count_text = file.readline()
    name = file.read(5)
    score_text = file.readline()

print(count_text.strip()) # 3
print(name) # Jonas
print(score_text.strip()) # 85
```

The first call retrieves the student count, the second reads the five characters in `Jonas`, and the third retrieves the rest of that student's line. The `strip()` method removes surrounding whitespace for display. Both `read()` and `readline()` return an empty string when there is nothing left to read.

When a file begins with a **record count**, the program can read that value separately and convert it into an integer. The `readlines()` method can then retrieve all the remaining lines as a **list of strings**. Since the first line has already been read, the list contains only student records.

```py
with open("scores.txt", "r") as file:
    student_count = int(file.readline())
    students = file.readlines()

print(student_count) # 3
print(students) # ['Jonas 85\n', 'Matas 72\n', 'Ieva 94\n']
print(students[0].strip()) # Jonas 85
```

The `int()` function accepts surrounding whitespace, so the count can be converted directly even though its line ends with `\n`. Each element in `students` is still a string. Use `strip()` when surrounding whitespace is unwanted, or `rstrip("\n")` when other whitespace must be preserved.

A **condition** can check whether the number of records actually read matches the count declared on the first line. This is useful before relying on the count to access records by index.

```py
if len(students) == student_count:
    print("Student count matches")
else:
    print("Student count does not match")

# Student count matches
```

The condition checks the number of record lines, not whether their contents are valid. It also does not stop the program if the count is incorrect. The following examples assume that the file contains the three valid student records shown above.

A common practical task is to **convert a record into separate values**. The program can use `split()` to turn a student record into a list of fields, access those fields by index, and convert the score into an integer.

```py
fields = students[0].split()
name = fields[0]
score = int(fields[1])

print(fields) # ['Jonas', '85']
print(name) # Jonas
print(score + 5) # 90
```

The list `fields` contains strings because the data came from a text file. Converting `"85"` with `int()` allows the program to perform arithmetic rather than string operations. The `split()` method already ignores surrounding whitespace when called without an argument, so `strip()` is not needed before it.

The program can select another student by changing the list index. Since indexes begin at zero, the second student's record is stored at index `1`.

```py
fields = students[1].split()
name = fields[0]
score = int(fields[1])

print(name, "scored", score) # Matas scored 72
print(100 - score) # 28
```

When the program needs all the scores, it can use a **loop** to process the records and `append()` to collect the converted values in a new list. The student count can be used as the loop limit when the file is known to contain the stated number of records.

```py
scores = []

for i in range(student_count):
    fields = students[i].split()
    scores.append(int(fields[1]))

print(scores) # [85, 72, 94]
```

This pattern transforms a list of student records into a list of integers. When the program needs to process every record actually read rather than use the declared count, it can loop directly over the records using `for student in students`.

Once the scores have been collected, the program can perform several calculations without reading or converting the file again.

```py
total = sum(scores)
average = total / len(scores)
highest = max(scores)
lowest = min(scores)

print(total) # 251
print(round(average, 2)) # 83.67
print(highest) # 94
print(lowest) # 72
```

The average, highest score, and lowest score calculations require a nonempty score list. The program can also use the **`sort()` method** to arrange the scores in ascending or descending order.

```py
scores.sort()
print(scores) # [72, 85, 94]

scores.sort(reverse=True)
print(scores) # [94, 85, 72]
```

The `sort()` method changes the list itself rather than returning a new list. After the second call, `scores` contains the values in descending order. Sorting the list does not change the contents of `scores.txt`.

The program can also collect a particular field from every record. For example, it can build a list of student names and use `join()` to combine them into one string for display.

```py
names = []

for student in students:
    fields = student.split()
    names.append(fields[0])

print(names) # ['Jonas', 'Matas', 'Ieva']
print(", ".join(names)) # Jonas, Matas, Ieva
```

The `join()` method requires strings. If the program needs to combine integer scores into text, it must first convert each score using `str()`. The following example uses the scores that were previously sorted in descending order.

```py
score_texts = []

for score in scores:
    score_texts.append(str(score))

result = " ".join(score_texts)

print(score_texts) # ['94', '85', '72']
print(result) # 94 85 72
```

A condition can also make a decision using a converted value. For example, the program can check whether the first student's score meets a minimum requirement.

```py
fields = students[0].split()
name = fields[0]
score = int(fields[1])

if score >= 80:
    print(name, "passed")
else:
    print(name, "did not pass")

# Jonas passed
```

Sorting the scores alone no longer shows which student received each score. To **sort complete student records**, the program can supply a `key` function to the `sort()` method. The key function receives one record and returns the value Python should use when comparing it with other records.

```py
def get_score(student):
    fields = student.split()
    return int(fields[1])


students.sort(key=get_score, reverse=True)

for student in students:
    print(student.strip())

# Ieva 94
# Jonas 85
# Matas 72
```

The `get_score()` function extracts and converts each score, so Python compares integers rather than strings. The `reverse=True` argument places the highest score first. Sorting the complete records keeps each student's name connected to the correct score. The function name is passed as `key=get_score` without parentheses because `sort()` calls it for each record.

The `students` list is now arranged by score rather than by its original position in the file. For example, the program can retrieve the highest-scoring student directly from the first element.

```py
fields = students[0].split()
name = fields[0]
score = int(fields[1])

print(name, "scored", score) # Ieva scored 94
```

A different key can arrange the same records by student name. The following example sorts the list by name in reverse alphabetical order.

```py
def get_name(student):
    return student.split()[0]


students.sort(key=get_name, reverse=True)

for student in students:
    print(student.strip())

# Matas 72
# Jonas 85
# Ieva 94
```

Each call to `sort()` replaces the list's current order with the requested order. The records in `scores.txt` remain unchanged because the program has only modified the list in memory.

Another useful pattern is to read the remaining text as one string and then use `splitlines()` to create a list without the line endings. This can be convenient when the program needs to rearrange or combine complete records.

```py
with open("scores.txt", "r") as file:
    student_count = int(file.readline())
    students = file.read().splitlines()

summary = " | ".join(students)

print(summary) # Jonas 85 | Matas 72 | Ieva 94
```

Reading the file again retrieves the records in their stored order, regardless of how the previous list was sorted.

When the same reading operation is needed in several places, it can be placed inside a **function**. The function can accept a file path and return the count and student records, leaving the calling code to decide how to process them.

```py
def read_students(path):
    with open(path, "r") as file:
        student_count = int(file.readline())
        students = file.read().splitlines()

    return student_count, students


student_count, students = read_students("scores.txt")
students.sort(key=get_score, reverse=True)

print(student_count) # 3
print(students[0]) # Ieva 94
```

The function closes the file before returning its results. The calling code then uses the previously defined `get_score()` function to sort the returned list. Separating reading from processing allows the same reading function to support different tasks, such as calculating an average, selecting a student, sorting records, or preparing text to save.

These patterns connect file reading with the operations programs commonly perform on data. Text is read as strings, separated into useful values, converted when calculations or comparisons are needed, and collected or arranged for further use. The next section explores **writing to files**, which allows programs to save those results.

## Writing to Files

**Writing to a file** allows a program to save data for later use. After opening a text file in a mode that permits writing, the program can use the `write()` method to store a string in it. The `"w"` mode creates the file if it does not exist or removes its existing contents when it is opened. Python closes the file automatically when the `with` block ends. The following examples use `results.txt` to store data and processing results.

```py
with open("results.txt", "w") as file:
    file.write("Student results")

# Contents of results.txt
# Student results
```

Unlike `print()`, **`write()` does not add a newline** after the text. Multiple calls write their strings consecutively, so newline characters must be included when the text should appear on separate lines.

```py
with open("results.txt", "w") as file:
    file.write("Student results\n")
    file.write("Name Score\n")

# Contents of results.txt
# Student results
# Name Score
```

Opening the file again in `"w"` mode replaces its previous contents. To **add content without replacing existing data**, open the file in append mode using `"a"`. This mode writes at the end of the file and creates it if it does not exist.

When reading from a text file, numeric values are retrieved as strings and converted into integers or floating point numbers when calculations are needed. Writing performs the opposite operation. The program must **convert values into text** before storing them. For example, a student's name and integer score can be combined into a single record and appended to the existing file.

```py
name = "Jonas"
score = 85

record = name + " " + str(score)

with open("results.txt", "a") as file:
    file.write(record + "\n")

# Contents of results.txt
# Student results
# Name Score
# Jonas 85
```

The variable `score` remains an integer that can be used in calculations, while `record` contains the text prepared for the file. A formatted string provides another way to prepare the complete line using `f"{name} {score}\n"`. Append mode does not insert a newline before writing, so the existing content must end with a newline if the new record should appear on a separate line.

The program can also retrieve existing data from the `scores.txt` file introduced in the previous section and save it to `results.txt`. The input file contains a student count followed by individual student records.

```py
with open("scores.txt", "r") as file:
    student_count = int(file.readline())
    students = file.read().splitlines()

with open("results.txt", "w") as file:
    file.write(str(student_count) + "\n")
    file.write("\n".join(students) + "\n")

# Contents of results.txt
# 3
# Jonas 85
# Matas 72
# Ieva 94
```

The reading operation retrieves the student count and records separately. The writing operation converts the count into text and combines the records using `join()`. Since `splitlines()` removes the line endings, `"\n".join(students)` inserts newline characters between the records. The final newline is added separately. The original `scores.txt` file remains unchanged.

A **condition** can determine which information should be saved. For example, the program can check whether the number of student records matches the count declared in the input file and append the corresponding message.

```py
if len(students) == student_count:
    message = "Student count matches"
else:
    message = "Student count does not match"

with open("results.txt", "a") as file:
    file.write(message + "\n")

# Appended content
# Student count matches
```

Preparing the message before opening the file keeps the decision separate from the writing operation. Opening the file in append mode preserves the previously saved records and adds the selected message after them. The condition reports whether the count matches but does not prevent further processing.

As demonstrated in the reading section, the program can use functions to extract individual fields from student records. The following functions retrieve a student's name and convert the score into an integer.

```py
def get_name(student):
    return student.split()[0]


def get_score(student):
    fields = student.split()
    return int(fields[1])


names = []
scores = []

for student in students:
    names.append(get_name(student))
    scores.append(get_score(student))
```

The loop collects names and numeric scores into separate lists. These lists can then be used to prepare different representations of the data and perform calculations without reading the input file again. The following examples assume that the file contains the three valid student records introduced in the previous section.

When several strings need to be written on one line, the program can combine them using `join()`. For example, the student names can be separated by commas and appended to the results file.

```py
with open("results.txt", "a") as file:
    file.write("\nNames\n")
    file.write(", ".join(names) + "\n")

# Appended content
#
# Names
# Jonas, Matas, Ieva
```

The `join()` method requires strings. If the program needs to combine integer scores into text, it must first convert each score using `str()`.

```py
score_texts = []

for score in scores:
    score_texts.append(str(score))

with open("results.txt", "a") as file:
    file.write("\nScores\n")
    file.write(" ".join(score_texts) + "\n")

# Appended content
#
# Scores
# 85 72 94
```

The loop converts each integer before adding it to `score_texts`. The original `scores` list continues to contain integers, allowing the program to perform calculations using those values.

The program can calculate the total, average, highest, and lowest scores using the same operations introduced in the reading section and append the calculated results to the file.

```py
total = sum(scores)
average = total / len(scores)
highest = max(scores)
lowest = min(scores)

with open("results.txt", "a") as file:
    file.write(f"\nTotal {total}\n")
    file.write(f"Average {average:.2f}\n")
    file.write(f"Highest {highest}\n")
    file.write(f"Lowest {lowest}\n")

# Appended content
#
# Total 251
# Average 83.67
# Highest 94
# Lowest 72
```

The calculations use numeric values, while the formatted strings convert the results into text. The `.2f` format specification represents the average with two decimal places. The average, highest score, and lowest score calculations require a nonempty score list.

A condition can also determine which message should accompany the calculated results. For example, the program can check whether the average meets a chosen minimum.

```py
if average >= 80:
    message = "Average meets the minimum"
else:
    message = "Average is below the minimum"

with open("results.txt", "a") as file:
    file.write(message + "\n")

# Appended content
# Average meets the minimum
```

The selected message is appended immediately after the previously saved calculations.

The program can also **sort values before writing them**. For example, it can arrange the numeric scores in ascending order, convert them into strings, and save the resulting sequence.

```py
scores.sort()
score_texts = []

for score in scores:
    score_texts.append(str(score))

with open("results.txt", "a") as file:
    file.write("\nAscending scores\n")
    file.write(" ".join(score_texts) + "\n")

# Appended content
#
# Ascending scores
# 72 85 94
```

The `sort()` method changes the order of the numeric values in the list. The previously written scores remain unchanged because sorting only modifies the list in memory, and append mode adds the new arrangement to the file.

To arrange complete student records by score, the program can reuse the previously defined `get_score()` function as the sorting key.

```py
students.sort(key=get_score, reverse=True)

with open("results.txt", "a") as file:
    file.write("\nRanked students\n")
    file.write("\n".join(students) + "\n")

# Appended content
#
# Ranked students
# Ieva 94
# Jonas 85
# Matas 72
```

The key function extracts the numeric score from each record, while `reverse=True` places the highest score first. Sorting complete records keeps each student's name connected to the correct score.

Since the records are now arranged in descending score order, the program can retrieve the highest scoring student directly from the first element and save that record separately.

```py
with open("results.txt", "a") as file:
    file.write("\nBest student\n")
    file.write(students[0] + "\n")

# Appended content
#
# Best student
# Ieva 94
```

A different key function can arrange the same records by student name. The following example reuses `get_name()` to sort the records in reverse alphabetical order.

```py
students.sort(key=get_name, reverse=True)

with open("results.txt", "a") as file:
    file.write("\nReverse alphabetical order\n")
    file.write("\n".join(students) + "\n")

# Appended content
#
# Reverse alphabetical order
# Matas 72
# Jonas 85
# Ieva 94
```

Each call to `sort()` changes the current order of the list. Opening the file in append mode allows the program to save different arrangements of the same records without replacing previously written results.

The **`writelines()` method** writes multiple strings from an iterable, such as a list. Like `write()`, it does not insert spaces or newline characters between the strings. This makes it useful when the program has already prepared a list of complete lines.

For example, the program can add another student to the existing list, sort the updated records by score, and prepare each record with its ending newline before writing.

```py
students.append("Lukas 88")
students.sort(key=get_score, reverse=True)

records = []

for student in students:
    records.append(student + "\n")

with open("results.txt", "a") as file:
    file.write("\nUpdated student records\n")
    file.write(str(len(records)) + "\n")
    file.writelines(records)

# Appended content
#
# Updated student records
# 4
# Ieva 94
# Lukas 88
# Jonas 85
# Matas 72
```

Each iteration adds a newline to the student record before collecting it in `records`. The resulting list can be written directly using `writelines()`. Calculating the record count with `len()` ensures that the updated count matches the number of records being written. The original input file and previously saved calculations remain unchanged.

The program can also modify an existing record before saving another result. For example, it can retrieve the first student's name and score, increase the score by five, and replace the corresponding element in the list.

```py
name = get_name(students[0])
score = get_score(students[0])

score += 5
students[0] = f"{name} {score}"

with open("results.txt", "a") as file:
    file.write("\nModified student records\n")
    file.write("\n".join(students) + "\n")

# Appended content
#
# Modified student records
# Ieva 99
# Lukas 88
# Jonas 85
# Matas 72
```

The program converts the original score into an integer, performs the calculation, and constructs a replacement record. Assigning the new string to `students[0]` changes only that element of the list. Appending the updated records preserves the earlier results while saving the modified data.

When the same writing operation is needed in several places, it can be placed inside a **function**. The following function accepts a file path and a list of student records, then appends their count and contents to the specified file.

```py
def write_students(path, students):
    content = "\n".join(students)

    with open(path, "a") as file:
        file.write("\nStudent records\n")
        file.write(str(len(students)) + "\n")
        file.write(content + "\n")


write_students("results.txt", students)

# Appended content
#
# Student records
# 4
# Ieva 99
# Lukas 88
# Jonas 85
# Matas 72
```

The function calculates the student count from the supplied list and inserts newline characters between the records. The calling code does not need to prepare those newline characters separately. This example assumes that the list contains at least one record and that its elements do not already contain line endings. Since the file path and records are supplied as arguments, the same function can be reused to save different student lists.

Reading and writing files can be combined to perform complete data processing operations. A program can retrieve existing records, convert values into appropriate data types, perform calculations, modify or sort records, and save the processed results. Separating reading, processing, and writing into distinct operations makes programs easier to organize and allows the same functions to be reused for different tasks.

In [Inputs and Outputs Operations Level 4](../4_level/4_level_input_output_operations.md), we will build on these skills by exploring text and binary files, encoding and decoding, and structured data formats such as JSON.
