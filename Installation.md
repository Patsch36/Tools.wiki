Here’s an improved version of your instruction page with clear formatting and details for Windows, macOS, and Linux users:

---

# Efficient Usage of Command Line Tools

This guide explains how to use the provided command line tools in the most efficient way on **Windows**, **macOS**, and **Linux**. By creating simple scripts and adding them to your system’s path, you can run the tools quickly and easily from any terminal window.

---

## **Windows**

### 1. Create a Batch Script

For Windows, create a `.bat` script that allows you to run your Python script from the command line with ease.

#### Steps:
1. Open a text editor (e.g., Notepad).
2. Add the following content to the script:

```bat
@echo off
python <path-to-your-script>.py %*
```

- Replace `<path-to-your-script>` with the full path to your Python script.
- `%*` allows you to pass any additional arguments to the script when running it.

3. Save the file with a `.bat` extension, such as `run_my_script.bat`.

### 2. Add the Batch Script to Your Path

1. Move the `.bat` file to a directory that is in your system's PATH. If you’re unsure where, you can create a directory like `C:\Tools\scripts` and add it to the PATH environment variable.
   
2. To add the folder to your PATH:
   - Right-click **This PC** or **My Computer**.
   - Select **Properties** → **Advanced system settings** → **Environment Variables**.
   - In the **System variables** section, find **Path**, select it, and click **Edit**.
   - Add the full path to the directory where you saved the `.bat` file (e.g., `C:\Tools\scripts`).

Now, you can call the script directly from any command prompt window by typing the script name, e.g., `run_my_script`.

---

## **macOS & Linux**

On **macOS** and **Linux**, you can use a shell script to achieve similar results. Here’s how to set it up:

### 1. Create a Shell Script

1. Open a terminal.
2. Create a new file with a without extension, for example, `run_my_script`. If you leave the file extension, lateron the script is just started with its name:

```bash
touch run_my_script
```

3. Edit the file with your preferred text editor, for example:

```bash
nano run_my_script
```

4. Add the following content to the script:

```bash
#!/bin/bash
python3 <path-to-your-script>.py "$@"
```

- Replace `<path-to-your-script>` with the full path to your Python script.
- `$@` passes any arguments from the command line to your Python script.

5. Save the file and exit the text editor.

### 2. Make the Script Executable

Run the following command to give the script executable permissions:

```bash
chmod +x run_my_script
```

### 3. Add the Script to Your Path

1. Move the script to a directory that’s included in your system’s PATH, or add the directory where it’s stored to your PATH. For example, you can move it to `/usr/local/bin`:

```bash
sudo mv run_my_script /usr/local/bin/
```

2. If you prefer to keep it in a custom directory, you can add that directory to your PATH by editing your shell’s profile file (`~/.bashrc`, `~/.zshrc`, etc.):

```bash
echo "export PATH=\$PATH:/path/to/your/scripts" >> ~/.bashrc
source ~/.bashrc
```

### 4. Run the Script

Now, you can call the script from anywhere in the terminal by typing its name, like:

```bash
run_my_script
```