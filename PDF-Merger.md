# PDF Merger Script

This Python script merges all PDF files from a specified folder into a single output PDF file. It uses the `PyPDF2` library to read and merge the PDF files.

## Requirements

- Python 3.x
- `PyPDF2` library (can be installed via `pip install PyPDF2`)

## How It Works

The script loops through all files in the specified folder, looking for files with a `.pdf` extension. It appends each PDF file to a merger object. Once all PDF files have been added, it writes the merged output to the specified destination file.

### Parameters

1. **`folder_path`**: The path to the folder containing the PDF files to merge.
2. **`output_pdf`**: The name of the output PDF file (including path).

### Usage

Run the script from the command line with the following syntax:

```bash
python merge_pdfs.py <folder_path> <output_pdf>
```

### Example

```bash
python merge_pdfs.py /path/to/folder merged_output.pdf
```

This command will merge all PDFs found in the `/path/to/folder` directory and save the result as `merged_output.pdf`.

### Output

- The merged PDF will be saved to the specified output path.
- If no `.pdf` files are found in the folder, an error message will be printed, and the script will exit with a non-zero status.

### Error Handling

- The script checks whether the specified folder contains any PDF files. If none are found, it prints an error message and terminates.
- The output file will automatically have the `.pdf` extension appended if it does not already end with `.pdf`.