### Convert Markdown to LaTeX Script

This script simplifies the process of converting Markdown files to LaTeX format. It preprocesses Markdown content, converts it to HTML, and then transforms the HTML to LaTeX using a predefined LaTeX template.

---

### Features

1. **Preprocessing of Markdown Content**:  
   - Adjusts 2-space indentations in Markdown lists to 4-space indentations to ensure correct rendering in LaTeX.

2. **Markdown to HTML Conversion**:  
   - Uses the `markdown` library to parse Markdown content with support for extensions like tables, fenced code blocks, and table of contents.

3. **HTML to LaTeX Conversion**:  
   - Leverages `pypandoc` to transform the HTML content into LaTeX format, ensuring compatibility with LaTeX's formatting requirements.

4. **Template Support**:  
   - Includes a customizable LaTeX template. The placeholder `$$CONTENT$$` in the template is replaced with the generated LaTeX content.

---

### Usage

Run the script using the following command:

```bash
python convert_markdown_to_tex.py <input_markdown_file> <output_tex_file>
```

#### Parameters:
- `<input_markdown_file>`: Path to the Markdown file you want to convert.
- `<output_tex_file>`: Path where the resulting LaTeX file should be saved.

#### Example:
```bash
python convert_markdown_to_tex.py input.md output.tex
```

This command converts the `input.md` file into LaTeX format and saves the result as `output.tex`.

---

### Script Details

#### Functions

1. **`preprocess_markdown(content)`**:  
   - Converts 2-space list indentations into 4-space indentations for proper nesting in LaTeX.  
   - Uses regular expressions to identify and adjust the indentation levels.

2. **`convert_markdown_to_tex(markdown_file, tex_file, templatefile='Vorlage.tex')`**:  
   - Reads the input Markdown file.  
   - Preprocesses the content to adjust indentation.  
   - Converts the Markdown content to HTML using the `markdown` library.  
   - Converts the HTML content to LaTeX using `pypandoc`.  
   - Replaces the `$$CONTENT$$` placeholder in the LaTeX template with the converted LaTeX content.  
   - Saves the resulting LaTeX code to the specified output file.

#### Template File:
- The script requires a LaTeX template file (default: `Vorlage.tex`) that includes the `$$CONTENT$$` placeholder. Ensure this file is present and properly formatted.

---

### Error Handling

1. **Missing Input File**:  
   - If the specified Markdown file is not found, an error will be raised.

2. **Missing Template File**:  
   - If the LaTeX template file is not available, the script will raise an exception.

3. **Pypandoc Conversion Issues**:  
   - Ensure that `pypandoc` and its dependencies (like Pandoc) are installed correctly to avoid conversion errors.

---

### Prerequisites

1. **Python 3.x**:  
   - The script is compatible with Python 3.x.  

2. **Required Libraries**:  
   Install the following Python libraries before using the script:  
   ```bash
   pip install markdown pypandoc
   ```

3. **Pandoc**:  
   - The `pypandoc` library requires Pandoc to be installed on your system. Download and install it from [Pandoc's official website](https://pandoc.org/).

---

### Example Template (`Vorlage.tex`)

```latex
\documentclass [11pt, halfparskip] {scrartcl}

\usepackage{ucs}
\usepackage[utf8x]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[ngerman]{babel}

\usepackage{amsmath,amssymb,amstext}
\usepackage[sfdefault,scaled=.85]{FiraSans}
\usepackage{newtxsf}

\usepackage{tabularx}
\newcolumntype{L}[1]{>{\raggedright\arraybackslash}p{#1}} % linksbündig mit Breitenangabe
\newcolumntype{C}[1]{>{\centering\arraybackslash}p{#1}} % zentriert mit Breitenangabe
\newcolumntype{R}[1]{>{\raggedleft\arraybackslash}p{#1}} % rechtsbündig mit Breitenangabe

\usepackage{multicol}

\usepackage{longtable}
\usepackage{booktabs}

\RedeclareSectionCommand[
  beforeskip=18pt,
  afterskip=-0pt,
  runin=false,
]{section}

\providecommand{\tightlist}{%
  \setlength{\itemsep}{0pt}\setlength{\parskip}{0pt}}

\usepackage[headtopline=1pt, headsepline=.5pt, footbotline=1pt, footsepline=.5pt]{scrlayer-scrpage}
\pagestyle{scrheadings}

\title{}
\subtitle{}
\author{Patrick Scheich}
\date{\today{}, Strümpfelbach}

\ihead{}
\ohead{}
\chead{Stand \today}

\ifoot{\headmark}
\automark{section}
\cfoot{}
\ofoot{Seite \pagemark}



\begin{document}

  \begin{titlepage}
      \maketitle
      \thispagestyle{empty}
      \setcounter{page}{0}
  \end{titlepage}
  
  \tableofcontents

  $$CONTENT$$

\end{document}
```

Customize this template as needed for your specific LaTeX document requirements.

---

### Output

The resulting LaTeX file is ready for compilation into a PDF or other formats using standard LaTeX tools.
