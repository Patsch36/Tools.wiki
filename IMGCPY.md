This script allows you to copy an image to the system clipboard on **macOS, Linux, and Windows**. Once copied, you can paste it directly (`Cmd + V` or `Ctrl + V`) into any application that supports image pasting.

## Features
- **macOS:** Uses `pyobjc` for clipboard access.
- **Linux:** Supports `xclip` (X11) and `wl-copy` (Wayland).
- **Windows:** Uses `Pillow` and `pyperclip` to copy images.
- **Cross-Platform:** Automatically detects the operating system.

---

## Installation
If installed via the installation scripts, this is done automatically.
To ensure all dependencies are installed manually, run:
```sh
pip install pyobjc pillow pyperclip
```
### **Linux Users**
You may also need:
```sh
sudo apt install xclip  # For X11
sudo apt install wl-clipboard  # For Wayland
```

---

## Usage
Run the script with the image file path as an argument:
```sh
python copy_image.py path/to/image.png
```

### **Examples**
```sh
python copy_image.py my_image.png
python copy_image.py ~/Pictures/photo.jpg
```

---

## How It Works
### **macOS**
- Uses `pyobjc` to copy PNG images into the macOS clipboard.
- Allows pasting via `Cmd + V` into any application.

### **Linux**
- If `xclip` is available, it copies the image to the X11 clipboard.
- If `wl-copy` is installed, it works on Wayland.

### **Windows**
- Uses `Pillow` to open and convert images.
- `pyperclip` manages clipboard operations.

---

## Shell Alias (Optional)
If you use this script frequently, you can create a shell alias:
```sh
alias imgcopy='python /path/to/copy_image.py'
```
Now, you can copy images quickly:
```sh
imgcopy my_image.png
```

---

## Troubleshooting
### **Linux: `xclip` or `wl-copy` not found**
- Install them using:
  ```sh
  sudo apt install xclip  # For X11
  sudo apt install wl-clipboard  # For Wayland
  ```

### **Windows: `pyperclip` or `Pillow` errors**
- Ensure they are installed:
  ```sh
  pip install pillow pyperclip
  ```

### **macOS: `pyobjc` not installed**
- Install it using:
  ```sh
  pip install pyobjc
  ```
