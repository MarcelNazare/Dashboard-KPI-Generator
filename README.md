# KPI Generator

A Python-based CLI tool that analyzes CSV data files and uses Google's Gemini AI model to generate a comprehensive **Power BI KPI & Dashboard Blueprint**, complete with executive storytelling, multi-page report architecture, layout wireframes, and production-ready DAX measures.

---

## Overview

**KPI Generator** takes a CSV file (and the AI prompt template in `Prompt.txt`) and produces a structured Markdown report tailored to your dataset's schema, granularity, and columns:

* **Schema & Domain Discovery:** Identifies row grain, communication goals (comparison, composition, distribution, relationship), target personas, and column classifications (identifiers, dates, dimensions, measures).
* **Executive KPIs & Card Enhancements:** Recommends high-signal KPIs with exact formulas, business purpose, required columns, and Power BI card visual enhancements (variance badges, target indicators, sparklines).
* **Multi-Page Power BI Architecture:** Designs dedicated report pages, cross-filtering/highlighting interactions, slicers, bookmarks, drill-through flows, and clean layout wireframes following professional data visualization principles.
* **Production DAX Measures:** Generates well-commented DAX measures organized by folder (`_Core KPIs`, `_Time Intelligence`, `_Comparative & Ratios`, `_UI & Conditional Formatting`) using `VAR`/`RETURN` and `DIVIDE()`.

---

## Requirements

* **Python:** 3.11 or higher
* **Google API Key:** A valid API key for Google's Gemini AI model (`google-genai`)

---

## Installation

### 1. Clone or Download the Project

Download or clone the **KPI Generator** repository to your local machine.

### 2. Create a Virtual Environment (Recommended)

```cmd
python -m venv .venv

```

Activate the virtual environment:

```cmd
.venv\Scripts\activate

```

### 3. Install Dependencies

Install the required Python packages:

```cmd
pip install -r requirements.txt

```

Or install them individually:

```cmd
pip install dotenv>=0.9.9 google-genai>=1.60.0 pandas>=3.0.0

```

### 4. Configure Your API Key

Create a `.env` file in the project root directory and add your Google API key:

```env
api_key=your_google_api_key_here

```

> **Note:** Replace `your_google_api_key_here` with your actual Google Gemini API key. Do not commit `.env` to version control.

---

## Usage

### Command Line Interface

Run the tool using the `kpi_gen.bat` batch wrapper:

```cmd
kpi_gen.bat "path_to_data_directory" "filename.csv"

```

### Parameters

* **`path_to_data_directory`:** Path to the folder containing your CSV file(s).
* **`filename.csv`:** Name of the target CSV file to analyze.

### Example

```cmd
kpi_gen.bat "C:\Users\marcel\Documents\Projects\KPI Generator\sample data" dim_geography.csv

```

Running this command will:

1. Change into the project directory and activate `.venv`.
2. Parse `dim_geography.csv` from `sample data`.
3. Send the schema/data context and instructions from `Prompt.txt` to Google's Gemini model.
4. Save the generated KPI and Power BI dashboard blueprint as a Markdown file inside `markdowns/`.

### Output

Generated reports are saved with a timestamp in the `markdowns/` folder:

* Example: `markdowns/response_20260125_165703.md`
* Contains: The full 10-section KPI catalog, Power BI report blueprint, layout wireframes, and DAX measures based on your CSV.

---

## Project Structure

```text
kpi_gen.bat               # Windows batch script to activate venv and run the CLI
main.py                   # Core orchestration: CSV loading, Gemini API call, Markdown output
parser.py                 # CLI argument parsing and path/file validation
Prompt.txt                # Master prompt template for KPI & Power BI blueprint generation
pyproject.toml            # Project metadata and dependency configuration
requirements.txt          # Pinned/minimum Python package requirements
README.md                 # Project documentation
LICENSE                   # MIT License file
sample data/              # Sample CSV datasets for testing
  dim_geography.csv       # Example geography dimension file
markdowns/                # Generated Markdown KPI & dashboard reports

```

## File Descriptions

* **`main.py`:** Orchestrates CSV inspection, loads `Prompt.txt`, calls the Gemini API, and writes the Markdown output file.
* **`parser.py`:** Parses and validates command-line directory and CSV filename arguments.
* **`Prompt.txt`:** Holds the system/prompt instructions that generate the KPI recommendations, multi-page Power BI design, wireframes, and DAX measures.
* **`kpi_gen.bat`:** Automates environment activation and script execution on Windows.

---

## Troubleshooting

### `"Python not found"` error

* Ensure Python 3.11+ is installed and added to your system `PATH`.
* Verify with `python --version`.

### API Key or Gemini quota errors

* Confirm `.env` exists in the project root and contains `api_key=...` with no extra quotes or spaces.
* Verify your Google Gemini API key is active and has quota available.

### Virtual environment not activating

* Check that the `.venv` path inside `kpi_gen.bat` matches your virtual environment location.
* Update the activation line if needed: `call path\to\.venv\Scripts\activate.bat`.

### Permission denied errors

* On Windows, you may need to run the command prompt as Administrator, or execute `python main.py "path" "filename.csv"` directly.

---

## Development

### Running Directly with Python

```cmd
python main.py "C:\path\to\data" "filename.csv"

```

### Building an Executable

To create a standalone executable:

```cmd
pyinstaller --onefile main.py

```

---

## Dependencies

| Package | Version | Purpose |
| --- | --- | --- |
| `dotenv` | `>=0.9.9` | Loads environment variables from `.env` |
| `google-genai` | `>=1.60.0` | Google Gemini AI SDK client |
| `pandas` | `>=3.0.0` | CSV ingestion and tabular data handling |
| `pyinstaller` | `>=6.18.0` | Packages the script into a standalone executable |

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Support

For issues, improvements, or questions, check the project files (`main.py`, `parser.py`, `Prompt.txt`) or contact the maintainer.