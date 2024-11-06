This script allows you to easily translate text from your clipboard into any language supported by Google Translate. The translated text is automatically copied back into the clipboard, ready to be used elsewhere. It is useful for quickly translating snippets of text, whether it’s a phrase, sentence, or paragraph, without the need to manually type or paste anything into a translation tool.

## What the Script Does

- **Reads the text** from your clipboard.
- **Translates** the text into the specified language (using Google Translate).
- **Copies the translated text** back to the clipboard.
  
The script supports all languages available in Google Translate, identified by their respective ISO language codes.

## Prerequisites

Before running the script, ensure the following Python packages are installed:

- `pyperclip` (for clipboard operations)
- `googletrans` (for translation)

You can install these dependencies using pip:

```bash
pip install pyperclip googletrans==4.0.0-rc1
```

## How to Use the Script

### Command-Line Usage

To use the script, simply run it from the command line with the desired ISO language code as a parameter. The ISO code is a two-letter code representing the language you want to translate the clipboard text into. You can find the full list of supported languages and their codes [here](https://py-googletrans.readthedocs.io/en/latest/#google-translate-languages).

The general syntax is:

```bash
python translate_clipboard.py <language_code>
```

Where:
- `<language_code>` is the **ISO code** of the target language. For example, `de` for German, `fr` for French, `es` for Spanish, etc.

### Example Usage

1. **Translate text to German (ISO code `de`):**

   ```bash
   python translate_clipboard.py de
   ```

   This will translate the text currently in your clipboard into German and copy it back to your clipboard.

2. **Translate text to French (ISO code `fr`):**

   ```bash
   python translate_clipboard.py fr
   ```

   This will translate the text in your clipboard to French.

3. **Check Available Languages:**

   If you pass an invalid language code, the script will inform you of the valid options. It will list the available languages in the format: `language (ISO code)`.

### Error Handling

The script checks if the clipboard is empty before proceeding with the translation. If no text is available in the clipboard, you will see:

```
Die Zwischenablage ist leer.
```

If the specified language code is invalid, you will see an error message like this:

```
Ungültiger ISO-Code für die Sprache. Verfügbare Sprachen sind:
...
```

If there is an issue with the translation request, the script will catch any exceptions and display an error message.

## Script Breakdown

### `translate_clipboard(target_language)`
- **Functionality**: This function reads the text from the clipboard, translates it to the specified language, and copies the translated text back into the clipboard.
- **Parameters**:
  - `target_language`: The ISO language code of the target language (e.g., `en`, `de`, `fr`, etc.).

### `main()`
- **Functionality**: This part of the script parses command-line arguments and calls the `translate_clipboard()` function with the specified language.
- **Arguments**:
  - The user must specify the target language as an argument when running the script.
  - The script uses the `argparse` module to parse the command-line arguments.
  
  If the provided language code is not valid, it will list the available languages.

## Conclusion

This tool is a fast and convenient way to translate text from your clipboard into any language using Google Translate. It automates the process of copying and pasting, saving you time when you need quick translations.

### Related Links

- [Google Translate Languages](https://py-googletrans.readthedocs.io/en/latest/#google-translate-languages)
