Here’s a Markdown document explaining the script and its usage options, suitable for adding to a GitHub wiki:

---

# Google Search Script

This script allows users to search Google programmatically, open results in the default browser, or copy the URLs to the clipboard. It includes flexible options to filter results by keyword, select specific result numbers, and more.

## Requirements

To use this script, the following Python packages must be installed:

- `argparse` (standard library)
- `webbrowser` (standard library)
- `pyperclip`
- `googlesearch-python` (for querying Google search results)

Install the necessary packages with:
```bash
pip install pyperclip googlesearch-python
```

## Script Overview

The script provides functionality to:

1. Perform a Google search based on a provided query.
2. Select specific results by result number or keyword.
3. Open search results in the browser or copy URLs to the clipboard.

### Function: `google_search(query, result_num=1, key_string=None, open_url=True)`

- **Parameters**:
  - `query`: The search term.
  - `result_num`: Selects the nth result from the top 10 (defaults to the first result).
  - `key_string`: A keyword filter to select a specific result.
  - `open_url`: If `True`, opens the URL in the browser; if `False`, copies the URL to the clipboard.

## Usage

The script can be executed with different options to customize the search behavior. 

### Basic Syntax
```bash
python script.py [search_term] [result_num_or_key] [-k KEY] [-u]
```

### Parameters

1. **`search_term`**: (Optional) The term to search on Google.
2. **`result_num_or_key`**: (Optional) Either the result number (1-10) or a keyword to filter results.
3. **`-k` or `--key`**: Keyword filter to find specific results containing this string.
4. **`-u` or `--url_only`**: Copies the result URL to the clipboard instead of opening it in the browser.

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

## Error Handling

The script includes error messages for invalid `result_num` inputs and cases where no results match the keyword filter.

## Code Structure

- **`google_search()`**: Executes the search and handles result filtering and output.
- **`main()`**: Parses arguments and executes the search based on user input.

---

This page provides all necessary information to use the script effectively and add it to your workflow.