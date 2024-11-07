## Overview

This command line tool facilitates the establishment of an SSH tunnel by selecting a remote host from your SSH configuration file (`~/.ssh/config`) and then opening a tunnel to the chosen host on a specified port. It provides an interactive way to choose from available hosts and automatically sets up the SSH tunnel for you.

## Prerequisites

Before using this tool, ensure that you have the following:
- A valid SSH configuration file located at `C:/Users/Patrick/.ssh/config` (for Windows).
- Python 3.x installed on your system.
- Necessary dependencies installed (such as `argparse`).

## Installation

1. Clone this repository or copy the script to your local environment.
2. Ensure that the Python environment is set up correctly with required libraries.

No additional installation steps are required, as the script uses built-in Python libraries (`argparse`, `os`, `subprocess`, `sys`).

## Usage

To use the tool, run the following command in your terminal:

```bash
python ssh_tunnel.py --port <PORT>
```

- `--port <PORT>`: The port you want to use for the SSH tunnel. If not specified, you will be prompted to enter the port interactively.
- The script will then read the SSH configuration from the specified path, present you with a list of available hosts, and allow you to choose the desired one.

You can also just start it without port, it then will ask the port lateron in the process.

```bash
python ssh_tunnel.py
```

### Step-by-Step Usage:

1. **Run the script**:
   Open a terminal and run the script with the desired port, or let it prompt you for a port:

   ```bash
   python ssh_tunnel.py --port 8080
   ```

   If you don't specify the port, the script will ask you for the port interactively.

2. **Choose a host**:
   The script will display a list of available hosts from your `~/.ssh/config` file. You will be asked to select one.

3. **Establish the SSH Tunnel**:
   Once you've selected the host and provided the port, the script will attempt to establish an SSH tunnel to the selected host.

   - If the tunnel is successfully established, you will see a confirmation message.
   - If there is an error while trying to set up the tunnel, you will be notified.

## How it Works

1. **Read SSH Configuration**:
   The script starts by reading the SSH configuration file (`~/.ssh/config`) to gather hostnames and user details for all configured SSH hosts.

2. **Host Selection**:
   Using the `MenuSelector` class, it displays a menu of available hosts, where you can select the one you want to connect to. This is done interactively using simple keyboard inputs.

3. **SSH Tunnel Creation**:
   Once a host is selected, the tool builds an SSH tunnel using the `ssh -L` command and runs it in a subprocess. The tunnel binds the selected port locally to the specified remote host.

4. **Error Handling**:
   If the command fails (e.g., invalid SSH config or connection issues), the script will print an error message and terminate.

## Example

### Example 1: Running with a Port Argument

```bash
python ssh_tunnel.py --port 8080
```

Output:

```bash
Wählen Sie einen Host aus:
1. user1 at 192.168.0.1
2. user2 at 192.168.0.2
...
Geben Sie den Port für den SSH Tunnel ein: 8080
Establishing SSH tunnel to 192.168.0.1 on port 8080...
ssh -L 8080:192.168.0.1:8080 user1@192.168.0.1 -N
SSH tunnel established to 192.168.0.1:8080 as user1
```

### Example 2: Running without a Port Argument

```bash
python ssh_tunnel.py
```

Output:

```bash
Wählen Sie einen Host aus:
1. user1 at 192.168.0.1
2. user2 at 192.168.0.2
...
Geben Sie den Port für den SSH Tunnel ein: 8080
Establishing SSH tunnel to 192.168.0.1 on port 8080...
ssh -L 8080:192.168.0.1:8080 user1@192.168.0.1 -N
SSH tunnel established to 192.168.0.1:8080 as user1
```

## Customization

You can customize the tool to work with different paths for the SSH configuration file or add more specific command-line options to modify behavior. Adjustments can be made in the script to cater to specific use cases.

## Troubleshooting

- **SSH Configuration Not Found**: Ensure the `SSH_CONFIG_PATH` is set correctly to the path of your SSH config file.
- **Command Execution Fails**: If the tunnel command fails, verify the remote server is accessible and that your credentials in the SSH config file are correct.
- **Permissions Issues**: Ensure that the script has permission to execute the `ssh` command and access the SSH config file.