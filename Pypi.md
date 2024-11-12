This Python script enables users to search for Python packages on PyPI (Python Package Index), copy the installation command to their clipboard, and optionally install the package directly. Using `curl` and `BeautifulSoup`, the script fetches information from the PyPI website and extracts the `pip` installation command.

---

### Features

- **PyPI Package Search**: Searches PyPI for a specified package.
- **Automatic Clipboard Copy**: Copies the `pip install` command to the clipboard.
- **Optional Installation**: Can install the package automatically if the `--install` flag is set.
- **Fallback Search**: If a direct match isn't found, it performs a broader search and picks the first result.

---

### Usage

Run the script from the command line with the following format:

```bash
python pypi_search.py <package_name> [-i]
```

- **`<package_name>`**: The name of the package to search for on PyPI.
- **`-i` or `--install`**: Optional flag to install the package automatically.

**Examples**:
1. **Search for a package** (e.g., `requests`) and copy the install command to clipboard:
   ```bash
   python pypi_search.py requests
   ```

2. **Search and install** the package directly:
   ```bash
   python pypi_search.py requests -i
   ```

---

### Script Details

- **`fetch_url(url)`**: 
    - Uses `curl` to fetch the HTML content of the provided `url` and parses it with `BeautifulSoup`.
    - Returns the parsed HTML content.

- **`extract_pip_command(soup)`**: 
    - Extracts the `pip` installation command if it is found on the page.
    - Looks for an HTML element with the id `"pip-command"` to identify the install command.
    - If found, it returns the command text; otherwise, it returns `None`.

- **`pypi_search(query, install=False)`**:
    - Main function to perform the PyPI search and installation.
    - Constructs the PyPI URL for the specified package `query`.
    - If a direct match is found, it copies the `pip install` command to the clipboard and optionally installs the package.
    - If no exact match is found, it searches the PyPI search results page, selects the first result, and repeats the process.
    - Returns the `pip install` command or "No results found."

- **Command-line Arguments**:
  - **`query`**: Specifies the package name to search for on PyPI.
  - **`-i` or `--install`**: Optional flag to install the package.

### Error Handling

- **No Results Found**: If no matching package is found, it returns "No results found."
- **Network Errors**: The script depends on network connectivity to access PyPI. Ensure network access is available.

### Dependencies

- **Python 3.x**
- **Modules**:
  - `subprocess`: For running shell commands.
  - `BeautifulSoup` (from `bs4`): For parsing HTML.
  - `pyperclip`: For copying text to the clipboard.
