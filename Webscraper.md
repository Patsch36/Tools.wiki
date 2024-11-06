# Scrape HTML Code and Copy to Clipboard

This Python script scrapes the HTML code from a specified URL, removes `<style>` and `<script>` tags, and copies the cleaned HTML code to the clipboard. It’s particularly useful when you need the raw HTML content of a webpage without any embedded styles or scripts.

## What the Script Does

1. **Requests the HTML content** of a webpage via the provided URL.
2. **Parses the HTML** using BeautifulSoup to clean it by removing any `<style>` and `<script>` elements.
3. **Copies the cleaned HTML code** to the clipboard using `pyperclip`.
4. **Handles errors** if the URL request fails or is unreachable.

## Prerequisites

Ensure the following Python libraries are installed before running the script:

- `requests`: For making HTTP requests.
- `beautifulsoup4`: For parsing and manipulating HTML.
- `pyperclip`: For clipboard operations.

To install the required libraries, run:

```bash
pip install requests beautifulsoup4 pyperclip
```

## How to Use the Script

### Command-Line Usage

To run the script, use the following syntax in your command-line interface (CLI):

```bash
python scrape_and_copy.py <url>
```

Where:
- `<url>` is the **webpage URL** you want to scrape.

### Example Usage

1. **Scrape a URL and copy the HTML code** (without `<style>` and `<script>` tags) to your clipboard:

   ```bash
   python scrape_and_copy.py https://example.com
   ```

2. **Error Handling**: If there is an issue with the URL or the HTTP request, you will see an error message like:

   ```
   Fehler beim Abrufen der URL: <error details>
   ```

   Example of an unsuccessful URL request:
   
   ```
   Fehler beim Abrufen der URL: 404 Client Error: Not Found for url: https://example.com
   ```

### Output

- If successful, the script will print the following message to indicate the HTML code has been copied:

  ```
  HTML-Code (ohne <style> und <script>-Tags) wurde in die Zwischenablage kopiert.
  ```

- The raw HTML content (minus `<style>` and `<script>` tags) will be copied to your clipboard, ready to be pasted into any application.

## Script Breakdown

### `scrape_and_copy(url)`
- **Functionality**: This function handles the HTTP request, parses the HTML, removes unnecessary tags, and copies the cleaned HTML to the clipboard.
- **Parameters**:
  - `url`: The URL of the webpage to scrape.

### `main()`
- **Functionality**: This part of the script handles command-line argument parsing using `argparse` and calls the `scrape_and_copy()` function.
- **Arguments**:
  - The user specifies the URL to scrape when running the script.

## Conclusion

This script is useful for scraping the raw HTML content of a webpage and cleaning it of unnecessary `<style>` and `<script>` tags. It automates the process of copying the cleaned HTML to the clipboard, which can then be used for further processing or analysis.

### Related Links

- [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [Requests Documentation](https://requests.readthedocs.io/en/latest/)