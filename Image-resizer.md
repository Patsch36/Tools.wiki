This Python script allows you to resize an image by providing a scaling factor and the filename as input parameters. The script uses the `Pillow` library to change the image size and save the result under a new filename.

## Requirements

- Python 3.x
- `Pillow` library (for image processing)

Install `Pillow` with the following command:
```bash
pip install Pillow
```

## How It Works

The script reads an image, resizes it according to the given scaling factor, and saves it with a new filename. The new filename includes the scaling factor to differentiate between versions.

### Parameters

The script expects two parameters:

1. **Filename** (`filename`): The path to the image that should be resized.
2. **Factor** (`factor`): The scaling factor that determines how much the image should be enlarged or reduced. A value of `1.0` means no change in size.

### Usage

```bash
python script.py <Filename> <Factor>
```

- **`<Filename>`**: The path to the image to be resized (e.g., `image.jpg`).
- **`<Factor>`**: The scaling factor (e.g., `0.5` to reduce the image by half or `2` to double its size).

### Example

#### Example 1: Resize an image by a factor of 1.5

```bash
python script.py image.jpg 1.5
```

This will resize the image `image.jpg` by a factor of 1.5 and save it as `image_resized_1.5.jpg`.

#### Example 2: Resize an image by a factor of 0.5

```bash
python script.py image.jpg 0.5
```

This will reduce the image `image.jpg` by a factor of 0.5 and save it as `image_resized_0.5.jpg`.

### Error Handling

The script will display an error message if:
- The filename is invalid or the image cannot be opened.
- The scaling factor is not a valid numeric value.

## Code Details

- **Image Processing**: The script opens the image and calculates the new size based on the provided scaling factor. The method `Image.Resampling.LANCZOS` is used for high-quality resizing.
- **Filename Generation**: The new filename consists of the original name and the scaling factor (e.g., `image_resized_1.5.jpg`).