# python-assignment-4
# Python File Handling Tasks 📂

This README contains two Python file handling tasks that demonstrate reading, writing, and appending to files, as well as error handling.

---

## ✅ Task 1: Read a File and Handle Errors

### 🔹 Problem Statement:
Write a Python program that:
1. Opens and reads a text file named `sample.txt`.
2. Prints its content line by line.
3. Handles errors gracefully if the file does not exist.

### 💡 Python Code:
```python
try:
    with open("sample.txt", "r") as file:
        print("Reading file content:")
        for idx, line in enumerate(file, start=1):
            print(f"Line {idx}: {line.strip()}")
except FileNotFoundError:
    print("Error: The file 'sample.txt' was not found.")
```

### 🧪 Sample Output (File Exists):
```
Reading file content:
Line 1: This is a sample text file.
Line 2: It contains multiple lines.
```

### 🧪 Sample Output (File Does Not Exist):
```
Error: The file 'sample.txt' was not found.
```

---

## ✅ Task 2: Write and Append Data to a File

### 🔹 Problem Statement:
Write a Python program that:
1. Takes user input and writes it to a file named `output.txt`.
2. Appends additional data to the same file.
3. Reads and displays the final content of the file.

### 💡 Python Code:
```python
text_to_write = input("Enter text to write to the file: ")
with open("output.txt", "w") as file:
    file.write(text_to_write + "\n")
print("Data successfully written to output.txt.")

text_to_append = input("\nEnter additional text to append: ")
with open("output.txt", "a") as file:
    file.write(text_to_append + "\n")
print("Data successfully appended.")

print("\nFinal content of output.txt:")
with open("output.txt", "r") as file:
    print(file.read())
```

### 🧪 Sample Output:
```
Enter text to write to the file: Hello, Python!
Data successfully written to output.txt.

Enter additional text to append: Learning file handling in Python.
Data successfully appended.

Final content of output.txt:
Hello, Python!
Learning file handling in Python.
```

---

## 🚀 How to Run
Save each task in its own `.py` file (e.g., `read_file.py`, `write_append_file.py`) and run via terminal:
```bash
python read_file.py
```

---

## 👩‍💻 Author
**Rajnandini Patel**  
B.Tech CSE Student, LNCT Bhopal
