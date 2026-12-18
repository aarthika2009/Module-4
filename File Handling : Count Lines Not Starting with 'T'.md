# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program  to merge two files into a third file.

## 🧠 Algorithm

1. Start the program.
2. Define a helper function `create_file(file_path, content)` that opens a file in write mode (`'w'`) and writes `content` to it.
3. Define a helper function `read_file(file_path)` that opens a file in read mode (`'r'`) and returns its contents.
4. Define `merge_files(file1_path, file2_path, output_file_path)` to read `file1_path` into `content1` and `file2_path` into `content2`.
5. Concatenate `content1 + content2` and pass the result to `create_file(output_file_path, ...)` to write the merged output to the third file.
6. Stop the program.
   
## 🧾 Program

def create_file(file_path, content):

    with open(file_path, 'w') as file:
    
        file.write(content)


def merge_files(file1_path, file2_path, output_file_path):

    content1=read_file(file1_path)
    
    content2=read_file(file2_path)
    
    create_file(output_file_path, content1+content2)

def read_file(file_path):

    with open(file_path, 'r') as file:
    
        return file.read()
   
## Output
<img width="1018" height="478" alt="Screenshot 2026-12-18 183940" src="https://github.com/user-attachments/assets/5f479dd0-fe43-47aa-a143-7006905e1899" />

## Result
Successfully wrote a Python program to merge two files into a third file.
