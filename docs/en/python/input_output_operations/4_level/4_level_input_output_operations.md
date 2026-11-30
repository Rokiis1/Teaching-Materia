# Level 4

## Table of Contents: Inputs and Outputs Operations

- [Text and Binary Files](#text-and-binary-files)
- [Encoding and Decoding](#encoding-and-decoding)

## Text and Binary Files

Files store data as bytes, but Python provides two ways to work with their contents. **Text mode**, the default when opening a file, reads and writes strings by converting between characters and bytes using a character encoding. It is commonly used for formats such as `.txt`, `.csv`, `.json`, and `.py`, but reading a file as text does not interpret its structure. For example, `read()` retrieves the text of a JSON file rather than converting it into a Python dictionary. We will explore how to read and write structured JSON data in [Inputs and Outputs Operations Level 4](../4_level/4_level_input_output_operations.md).

**Binary mode** works directly with bytes without converting them to or from text. Reading a file in this mode returns a `bytes` object, which represents a sequence of byte values. Python also allows bytes to be written directly in code using a bytes literal, formed by placing `b` before the quotation marks.

```py
text = "Hello"
data = b"Hello"

print(type(text)) # <class 'str'>
print(type(data)) # <class 'bytes'>
print(list(data)) # [72, 101, 108, 108, 111]
```

Although the values look similar, `text` contains characters, while `data` contains five bytes. Each number in the list represents one byte value.

Binary mode is useful for images, audio files, and other data that must be handled without text conversion. To use it, add `b` to the file mode. The following example opens an existing image with `"rb"` and copies its bytes to another file using `"wb"`.

```py
with open("image.png", "rb") as file:
    data = file.read()

with open("copy.png", "wb") as file:
    file.write(data)

# copy.png contains the same bytes as image.png
```

The copy preserves the image's bytes without converting them to text. As with `"w"`, opening an existing file with `"wb"` removes its previous contents.

Text mode, by contrast, converts between bytes and characters. The next section explores how **encoding and decoding** make this possible.

## Encoding and Decoding

When working with text files, Python converts between strings and bytes using a **character encoding**, which defines how characters are represented as bytes. **Encoding** converts text into bytes, while **decoding** converts bytes back into text. Python strings represent Unicode text, and **UTF-8** is a widely used encoding that can represent every Unicode character. Some characters require one byte in UTF-8, while others require multiple bytes.

The `encode()` method converts a string into a `bytes` object using the specified encoding.

```py
text = "Café"
data = text.encode("utf-8")

print(data) # b'Caf\xc3\xa9'
print(type(data)) # <class 'bytes'>
print(len(text)) # 4
print(len(data)) # 5
```

The string contains four characters, but its UTF-8 representation contains five bytes because `é` requires two bytes, displayed as `\xc3\xa9`. The `decode()` method performs the reverse operation by interpreting bytes using the specified encoding and returning a string.

```py
text = data.decode("utf-8")

print(text) # Café
print(type(text)) # <class 'str'>
```

To recover the original text correctly, the bytes must be decoded using the encoding that was used to create them. When a file is opened in text mode, Python handles these conversions automatically, and the `encoding` parameter specifies which encoding to use.

```py
with open("message.txt", "w", encoding="utf-8") as file:
    file.write("Café")

# message.txt contains "Café" encoded as UTF-8

with open("message.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content) # Café
```

Python encodes the string when writing and decodes the bytes when reading, so separate calls to `encode()` and `decode()` are unnecessary in text mode. If `encoding` is omitted, Python uses its default text encoding, which can depend on the Python version and environment. Specifying the encoding explicitly makes the intended text format clear.

A **`UnicodeDecodeError`** occurs when bytes cannot be decoded using the selected encoding. For example, the UTF-8 file created above contains two bytes representing `é` that ASCII cannot decode.

```py
with open("message.txt", "r", encoding="ascii") as file:
    content = file.read() # Raises UnicodeDecodeError
```

Using an incorrect encoding does not always raise an error. Some encodings can interpret the bytes but produce incorrect characters instead, so the preferred solution is to determine the file's actual encoding and use it when opening the file.

The `errors` parameter controls how Python handles encoding or decoding errors. Its default value is `"strict"`, which raises an exception when a conversion fails. When reading a file, `"replace"` substitutes a replacement character for data that cannot be decoded, while `"ignore"` skips that data.

```py
with open("message.txt", "r", encoding="ascii", errors="replace") as file:
    content = file.read()

print(content) # Caf��

with open("message.txt", "r", encoding="ascii", errors="ignore") as file:
    content = file.read()

print(content) # Caf
```

ASCII cannot decode either of the two bytes representing `é`, so `"replace"` substitutes `�` for each byte, while `"ignore"` discards both bytes.

!!! warning "Decoding Errors"
    Using `"replace"` or `"ignore"` can lose information. Prefer the correct encoding, and use these options only when that loss is acceptable.
