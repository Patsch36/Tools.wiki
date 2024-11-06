This Python script facilitates file transfers over SSH using SCP (Secure Copy Protocol). It allows you to upload or download a folder to/from a remote server by choosing from a list of SSH hosts defined in the SSH configuration file (`~/.ssh/config`) or by entering a custom IP address.

## Requirements

- Python 3.x
- `curses` library (installable via `pip install windows-curses` for macOS, already available on Linux)
- `scp` command available on your system

## Features

1. **SSH Host Selection**: The script parses your SSH configuration (`~/.ssh/config`) to list available hosts and lets you select one via a simple terminal interface.
2. **Custom IP Input**: You can also enter a custom IP address if the host isn't listed in your SSH configuration.
3. **Upload/Download**: You can upload or download folders to/from the remote host using SCP by specifying the direction (`to` for upload, `from` for download).

## How It Works

### Step 1: Host Selection
- The script reads the SSH configuration file and presents a list of hosts. 
- You can navigate through the list using the arrow keys and select a host to automatically fill the connection details (hostname and user).
- If the host is not listed, you can manually input the IP address and specify the username.

### Step 2: File Transfer
- After selecting a host or inputting an IP address, the script will prompt you to specify:
  - **Folder Path**: The local or remote folder to upload/download.
  - **Remote Path**: The target remote folder or the source for download.
  - **Direction**: Choose `'to'` to upload or `'from'` to download.

### Step 3: SCP Command Execution
- The script then constructs an SCP command based on the direction and paths, executing it via the `subprocess.run()` function to handle the file transfer.
  
## Usage

Run the script with the following syntax:

```bash
python ssh_copy.py <folder_path> <remote_path> <direction>
```

### Arguments:

- **`folder_path`**: The path to the folder you want to transfer (either local or remote).
- **`remote_path`**: The destination folder path on the remote server (or the source path if downloading).
- **`direction`**: The transfer direction, either `to` for uploading or `from` for downloading.

### Example:

```bash
python ssh_copy.py /local/folder /remote/folder to
```

This command uploads the contents of `/local/folder` to the remote server's `/remote/folder`.

```bash
python ssh_copy.py /local/folder /remote/folder from
```

This command downloads the contents of `/remote/folder` to the local `/local/folder`.

## How to Install Dependencies

You need the following dependencies to run the script:

```bash
pip install windows-curses  # On macOS, if needed
```

Make sure `scp` is available on your system. On Linux or macOS, this tool should be preinstalled.

## Error Handling

- If no valid PDF files are found during the transfer, the script will notify the user and exit.
- If a folder doesn't exist during an upload, an error will be shown.
- The script gracefully handles any errors during the SCP command execution and prints an appropriate error message.