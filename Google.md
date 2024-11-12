This script allows users to search Google programmatically, resolve acronyms to URLs, open results in the default browser, or copy the URLs to the clipboard. It includes flexible options to filter results by keyword, select specific result numbers, and resolve acronyms stored in a text file.

### Requirements

To use this script, the following Python packages must be installed:

- `argparse` (standard library)
- `webbrowser` (standard library)
- `pyperclip`
- `googlesearch-python` (for querying Google search results)
- `tools.curses_wrapper` (for menu selection, optional)

Install the necessary packages with:

```bash
pip install pyperclip googlesearch-python
```

### Script Overview

The script provides functionality to:

- Perform a Google search based on a provided query.
- Select specific results by result number or keyword.
- Open search results in the browser or copy URLs to the clipboard.
- Resolve acronyms to URLs using a stored list of acronyms in a text file.
- Optionally use a menu to select from a list of stored acronyms.

### Function: `google_search(query, result_num=1, key_string=None, open_url=True)`

**Parameters:**
- `query`: The search term.
- `result_num`: Selects the nth result from the top 10 (defaults to the first result).
- `key_string`: A keyword filter to select a specific result.
- `open_url`: If True, opens the URL in the browser; if False, copies the URL to the clipboard.

### Function: `resolve_acronym(ac)`

**Parameters:**
- `ac`: The acronym to resolve.
- Returns the URL associated with the acronym, or `None` if not found.

### Function: `select_acronym()`

Presents a menu of available acronyms and allows the user to select one. Returns the URL associated with the selected acronym.

### Usage

The script can be executed with different options to customize the search behavior.

#### Basic Syntax

```bash
python script.py [search_term] [result_num_or_key] [-k KEY] [-u] [-a ACRONYM] [-n ACRONYM LINK]
```

**Parameters:**
- `search_term`: (Optional) The term to search on Google.
- `result_num_or_key`: (Optional) Either the result number (1-10) or a keyword to filter results.
- `-k` or `--key`: Keyword filter to find specific results containing this string.
- `-u` or `--url_only`: Copies the result URL to the clipboard instead of opening it in the browser.
- `-a` or `--acronym`: Resolves an acronym to its associated URL.
- `-n` or or `--acronym_link`: New acronym link when acronym is given

### Examples

#### Example 1: Basic Search and Open Result

```bash
python script.py "Python programming"
```

This command searches for "Python programming" on Google and opens the first result in the browser.

#### Example 2: Open Specific Result Number

```bash
python script.py "Python programming" 3
```

Searches for "Python programming" and opens the third result.

#### Example 3: Filter by Keyword

```bash
python script.py "Python programming" -k "docs.python.org"
```

Searches for "Python programming" and opens the first result that contains "docs.python.org" in the URL.

#### Example 4: Copy URL Instead of Opening

```bash
python script.py "Python programming" -u
```

Searches for "Python programming" and copies the first result URL to the clipboard instead of opening it.

#### Example 5: Use Keyword in Place of Result Number

```bash
python script.py "Python programming" "wiki"
```

Searches for "Python programming" and opens the first result containing "wiki" in the URL.

#### Example 6: Search Using Clipboard Content

If no `search_term` is provided, the script uses the clipboard content as the search term.

```bash
python script.py
```

#### Example 7: Resolve Acronym

```bash
python script.py -a "PY"
```

This resolves the acronym "PY" to its associated URL, either opening it in the browser or copying it to the clipboard based on the `-u` flag.

```bash
python script.py -a
```

Opens a curses Selector with available acronyms.

#### Example 8: Add Acronym
```bash
python script.py -a google -n https://www.google.com
```

Adds new acronym to acronyms.

### Error Handling

The script includes error messages for:
- Invalid result number inputs.
- Cases where no results match the keyword filter.
- Missing acronym file or unresolved acronyms.

### Code Structure

1. **`google_search()`**: Executes the search and handles result filtering and output.
2. **`resolve_acronym()`**: Resolves a given acronym to its associated URL by looking it up in the `~/.acronymes.txt` file.
3. **`select_acronym()`**: Presents a menu to select from stored acronyms.
4. **`main()`**: Parses arguments and executes the search based on user input.

This page provides all necessary information to use the script effectively and add it to your workflow.

---

### Changes in the Latest Version

The current version introduces:
- Support for acronym resolution using a local file (`~/.acronymes.txt`).
- A menu-based acronym selection system using the `tools.curses_wrapper.MenuSelector`.
- Option to resolve and open URLs for acronyms, or copy them directly to the clipboard.
- A more flexible handling of search terms and result filtering, with improved argument parsing.

--- 

Die Änderungen und Erweiterungen, wie das Akronym-Management und die verbesserte Flexibilität bei der Nutzung von Suchergebnissen, wurden in dieser aktualisierten Dokumentation berücksichtigt.