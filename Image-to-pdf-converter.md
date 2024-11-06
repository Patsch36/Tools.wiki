Here’s a Markdown document explaining the script and its usage options, suitable for adding to a GitHub wiki:

---

# Image to PDF Converter Script

This script converts a set of images into a single PDF document. It takes either image paths passed via the command line or automatically collects images from the `./imgs` folder in the current working directory. The images are added to the PDF with proper aspect ratio, and the output PDF is saved in a newly created folder.

## Requirements

To use this script, the following Python packages must be installed:

- `Pillow` (for image processing)
- `fpdf` (for generating PDFs)
- `shutil` (for file handling)
- `os` and `sys` (standard libraries)

Install the necessary packages with:
```bash
pip install Pillow fpdf
```

## Script Overview

### Main Functionality

1. **Image Collection**: 
   - If image paths are passed as command-line arguments, it will use them. Otherwise, it fetches all images from the `./imgs` folder.
2. **PDF Creation**:
   - It converts each image to a page in the PDF, preserving the image’s aspect ratio and fitting it within the A4 page size.
3. **Saving Output**:
   - It saves the resulting PDF into a new folder named `output_<timestamp>`.
   - It also copies the images to the output folder and removes them from the original `./imgs` folder.

### Parameters

The script can be used with or without command-line arguments.

#### Without Arguments:
- The script will look for images in the `./imgs` folder.
- The images will be automatically sorted by creation time.

#### With Arguments:
- Pass the image paths directly as arguments. The script will process the listed images and generate the PDF from them.

### Usage

```bash
python script.py [image_path1] [image_path2] ... [image_pathN]
```

### Examples

#### Example 1: Convert Images from the `./imgs` Folder
```bash
python script.py
```
This will take all images from the `./imgs` folder and convert them into a PDF.

#### Example 2: Convert Specific Images
```bash
python script.py ./imgs/image1.jpg ./imgs/image2.png
```
This command will only use `image1.jpg` and `image2.png` to generate the PDF.

## Output

- A new folder will be created with the name `output_<timestamp>`, containing:
  - `output.pdf`: The generated PDF file.
  - `imgs/`: A copy of the original images (if images were passed as arguments, they will be copied to this folder).
- The original images in the `./imgs` folder will be deleted after processing.

### Folder Structure Example

```plaintext
output_2024.11.06-15.30.00/
    output.pdf
    imgs/
        image1.jpg
        image2.png
        ...
```

## Code Structure

- **Image Collection**:
  - The script first checks if image paths were provided via command-line arguments.
  - If not, it attempts to gather images from the `./imgs` folder.
  
- **PDF Creation**:
  - Each image is resized to fit within the A4 page size while maintaining its aspect ratio.
  
- **Saving Output**:
  - The script creates a timestamped output folder and saves the PDF and images there.
  - It deletes the original images from the `./imgs` folder.

---

This page provides all necessary information to use the script effectively and add it to your workflow.