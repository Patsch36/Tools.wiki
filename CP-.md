This script is a Python utility designed to copy a specified file to a designated destination on the local filesystem. It verifies the existence of the source file, creates any necessary destination directories, and copies the file, preserving its metadata (such as modification time). This script can be run from the command line, taking in two required arguments: the source file path and the destination path.

---

### Features

- **File existence check**: Ensures that the source file exists before proceeding with the copy.
- **Automatic directory creation**: If the destination directory does not exist, it will be created automatically.
- **Flexible destination handling**: Supports both a file path or directory as the destination. If a directory is provided, the source file will be copied into that directory.
- **Preservation of metadata**: Uses `shutil.copy2()` to copy the file, which preserves file metadata such as timestamps.

---

### Usage

To run the script, use the following command in the terminal:

```bash
python copy_file.py <source> <destination>
```

- **`<source>`**: Path to the source file you want to copy. If the path contains spaces, enclose it in quotes.
- **`<destination>`**: Path to the destination directory or file. If a directory is specified, the file will be copied into that directory. If a file path (including filename) is specified, the source file will be copied to that exact path.

**Example Usage**:
```bash
python copy_file.py ~/Documents/report.pdf ~/Backup
```
This command copies the file `report.pdf` from the `Documents` folder into the `Backup` folder. If `Backup` does not exist, it will be created automatically.

Alternatively:
```bash
python copy_file.py ~/Documents/report.pdf ~/Backup/new_report.pdf
```
This command copies `report.pdf` and renames it as `new_report.pdf` in the `Backup` folder.

---

### Script Breakdown

- **`copy_file(src, dest)`**: This function handles the main file-copying logic:
  - **Check for source existence**: If the source file does not exist, it outputs an error message and exits.
  - **Create destination directories**: If the specified destination directory doesn’t exist, it creates the necessary directory structure.
  - **Determine destination path**: If the destination is a directory, the file is copied into it with the original filename.
  - **Copy the file**: Using `shutil.copy2()` ensures that the file is copied with all metadata intact.

- **Command-line Arguments**:
  - **`source`**: Specifies the source file path.
  - **`destination`**: Specifies the destination path.

### Error Handling

- **File Not Found**: If the source file does not exist, an error message is displayed, and the copy operation is skipped.
- **Invalid Destination Path**: The script attempts to create any necessary directories if they do not already exist, avoiding errors due to missing directories.

---

### Prerequisites

- Python 3.x
- `shutil` and `os` modules (both are part of the Python Standard Library)
