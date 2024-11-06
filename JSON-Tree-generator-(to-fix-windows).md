This Python script generates a JSON representation of a directory structure. It scans a specified directory and its subdirectories, listing all files and directories. The structure is then saved or printed in a readable JSON format.

## Requirements

- Python 3.x

No additional external libraries are required for this script.

## How It Works

The script recursively scans a given directory and builds a tree-like structure of its contents. Each directory is represented as a dictionary with its name, type (directory or file), and its children (subdirectories and files).

### Parameters

1. **`path`**: The path of the directory to scan.

### Usage

When run, the script asks for two inputs:
1. **Directory Path**: The directory you want to scan.
2. **Print or Save**: You can choose to either print the JSON representation to the console or save it to a file.

```bash
python script.py
```

### Example

#### Example 1: Print the Directory Tree

```bash
Geben Sie das Verzeichnis an: /path/to/directory
Print or save to file? (p/s): p
```

This will print the JSON representation of the directory tree for `/path/to/directory` to the console.

#### Example 2: Save the Directory Tree to a File

```bash
Geben Sie das Verzeichnis an: /path/to/directory
Print or save to file? (p/s): s
```

This will save the directory tree for `/path/to/directory` as `directory_tree.json` in the current working directory.

### JSON Output

The directory tree is represented as a JSON string with the following format:

```json
{
    "name": "directory_name",
    "type": "directory",
    "children": [
        {
            "name": "file_or_directory_name",
            "type": "file_or_directory",
            "children": []
        },
        ...
    ]
}
```

- **`name`**: The name of the directory or file.
- **`type`**: Specifies whether the entry is a `directory` or `file`.
- **`children`**: A list of files and directories contained within the current directory. Files have an empty `children` list.

### Error Handling

The script silently ignores directories or files it cannot access due to permission errors, ensuring it continues to process the rest of the directory tree.
