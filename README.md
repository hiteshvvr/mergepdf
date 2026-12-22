# mergepdf

A lightweight Python utility to merge multiple PDF files into a single document—either through a graphical file picker or directly from the command line.

## ✨ Features
* **GUI File Selection:** Pick multiple files easily using your operating system's native file dialog (`easygui`).
* **CLI Support:** Run merges via a Python script or directly using `pymupdf`'s built-in command-line tools.
* **Fast & Offline:** Powered by `pymupdf` (`fitz`) for quick local processing with zero file uploads.

## 🛠️ Prerequisites
* Python 3.x
* [PyMuPDF](https://readthedocs.io) (`pymupdf`)
* [EasyGUI](https://sourceforge.net) (`easygui`)

## 🚀 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd mergepdf
   ```

2. **Install the required packages:**
   ```bash
   pip install pymupdf easygui
   ```

## 💻 Usage

### Option 1: Using the GUI File Picker
Run the dialogue script to open a system file selection window:
```bash
python joinpdf_dialogue.py
```
*Hold **Ctrl** (or **Cmd** on macOS) while clicking to select multiple PDF files.*

### Option 2: Using the Command Line Script
If you prefer running the command-line script directly:
```bash
python joinpdf_commandline.py
```

### Option 3: Quick One-Line Terminal Commands (`fitz`)
You can also merge PDFs directly in your terminal using `pymupdf`'s built-in CLI without running a script:

* **Merge specific files:**
  ```bash
  python -m fitz join -o output.pdf file1.pdf file2.pdf file3.pdf
  ```
* **Merge all PDFs in the current folder:**
  ```bash
  python -m fitz join -o output.pdf ./*.pdf
  ```
* **Merge PDFs matching a naming pattern:**
  ```bash
  python -m fitz join -o output.pdf ./report*.pdf
  ```

## 📁 Repository Structure
```text
mergepdf/
├── joinpdf_dialogue.py     # Merge PDFs using a graphical file selection window
├── joinpdf_commandline.py  # Merge PDFs via the command line
├── file1.pdf               # Sample PDF 1 for testing
├── file2.pdf               # Sample PDF 2 for testing
├── LICENSE                 # GPL-3.0 License
└── README.md               # Project documentation
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a Pull Request.

## 📄 License
This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.
