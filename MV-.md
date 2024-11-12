This script provides a simple way to move a file from one location to another on the local filesystem. It checks for the existence of the source file, creates any required directories at the destination, and moves the file, updating its location. The script accepts two arguments when run from the command line: the source file path and the destination path.

---

### Features

- **File existence verification**: Confirms that the source file exists before attempting to move it.
- **Automatic directory creation**: Creates the destination directory path if it doesn't already exist.
- **Flexible destination handling**: If a directory path is provided as the destination, the source file will be moved into that directory. If a file path (including the filename) is specified, the source file will be moved and renamed as specified.
- **Metadata handling**: As this script moves the file rather than copying it, the file's original metadata (such as modification time) is transferred along with the file.

---

### Usage

Run the script with the following command:

```bash
python move_file.py <source> <destination>
```

- **`<source>`**: The file path of the source file you want to move. Enclose the path in quotes if it contains spaces.
- **`<destination>`**: The destination path for the file. If this is a directory, the file will be moved into it, keeping its original filename. If it’s a full file path, the file will be moved and renamed accordingly.

**Examples**:
```bash
python move_file.py ~/Documents/report.pdf ~/Archive
```
This moves `report.pdf` from the `Documents` folder to the `Archive` folder. If `Archive` does not exist, it will be created.

Alternatively:
```bash
python move_file.py ~/Documents/report.pdf ~/Archive/old_report.pdf
```
This moves `report.pdf` to `Archive` and renames it `old_report.pdf`.

---

### Script Details

- **`move_file(src, dest)`**: This function performs the main operations of the script:
  - **Check source existence**: If the source file is missing, an error message is displayed, and the script exits.
  - **Create destination directories**: If the destination directory doesn’t exist, it creates the necessary directory structure.
  - **Determine destination path**: If the destination is a directory, the file is moved there with its original filename.
  - **Move the file**: The `shutil.move()` function is used to perform the move operation, which includes renaming if specified.

- **Command-line Arguments**:
  - **`source`**: Specifies the path to the file to be moved.
  - **`destination`**: Specifies the path to the destination directory or file.

### Error Handling

- **Source File Not Found**: If the specified source file does not exist, an error message is shown, and the move operation is skipped.
- **Invalid Destination Path**: If the destination path is incomplete, the script attempts to create any missing directories.

---

### Prerequisites

- **Python 3.x**: The script is compatible with Python 3.
- **Standard Library Modules**: `os` and `shutil`, both of which are included in Python’s Standard Library.
