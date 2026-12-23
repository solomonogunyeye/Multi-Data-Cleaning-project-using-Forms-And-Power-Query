<p align="center">
  <img src="Images/banner.png">
</p>

# Data Cleaning Project

## Project Overview

This repository showcases practical data cleaning workflows across three real-world datasets of varying complexity. Each project demonstrates systematic approaches to transforming messy, inconsistent data into analysis-ready formats using Excel formulas and Power Query. The focus is on data integrity, structural consistency, and reproducible cleaning techniques applicable to downstream analysis.

## Project Objectives

1. Transform raw, inconsistent datasets into clean, analysis-ready formats.
2. Standardise data types, date formats, and text casing across heterogeneous sources.
3. Resolve delimiter, alignment, and structural issues in unstructured text.
4. Document cleaning decisions and validate outputs before downstream use.

## Business Context

Organisations routinely receive data in inconsistent formats — mixed date styles, unstructured text, symbols in numeric fields, and misaligned columns. These issues prevent reliable time-based processing, accurate calculations, and downstream analysis. This project demonstrates how Excel formulas and Power Query can systematically address these problems, producing clean datasets ready for reporting and analysis.

## Business and Analytical Questions

- How can formatting inconsistencies across 8,800+ records be systematically eliminated?
- How can mixed date formats (MDY, DMY, ISO) be standardised to a single reliable format?
- How can an unstructured plain-text file with multiple delimiter types be converted into a structured tabular dataset?
- What cleaning decisions require manual validation versus automated processing?

## Dataset Overview

| Dataset | Source | Format | Rows | Columns | Key Issues |
|---|---|---|---|---|---|
| Netflix titles | Kaggle | CSV | 8,807 | 12 | Mixed data types, irregular spacing, symbol contamination |
| Generic sales data | Data cleaning competition | CSV | 100 | 8 | Mixed date formats, inconsistent text casing, blank values |
| Raw unstructured generic data | Data cleaning competition | TXT | 100 | Variable | Multiple delimiters (pipes, tabs, spaces), no headers, misaligned fields |

### Data Sources

| File | Purpose |
|---|---|
| `Raw dataset/netflix_titles - uncleaned.csv` | Raw Netflix titles dataset (input to Project 1) |
| `Cleaned dataset/netflix_titles.xlsx` | Cleaned Netflix titles (output of Project 1) |
| `Raw dataset/messy_generic_sales_data - Copy.csv` | Raw generic sales data (input to Project 2) |
| `Cleaned dataset/messy_generic_sales_data.xlsx` | Cleaned generic sales data (output of Project 2) |
| `Raw dataset/raw_unstructured_generic_data - Copy.txt` | Raw unstructured text (input to Project 3) |
| `Cleaned dataset/raw_unstructured_generic_data_cleaned.xlsx` | Cleaned structured data (output of Project 3) |

### Dataset Dimensions — Verified

| Dataset | Verified Rows | Verified Columns |
|---|---|---|
| Netflix titles | 8,807 | 12 |
| Generic sales data | 100 | 8 |
| Raw unstructured generic data | 100 lines | Variable (no fixed schema) |

## Technology Stack

| Technology | Role |
|---|---|
| **Microsoft Excel** | Primary tool — data entry, formulas, cleaning, validation, manual review |
| **Power Query** | Supporting tool — batch text parsing, delimiter splitting, schema definition |
| **Excel Functions** | `TRIM()`, `CLEAN()`, `SUBSTITUTE()`, `PROPER()`, `UPPER()`, `LOWER()`, `COUNTIF()`, `IF()`, `TEXT()`, `DATEVALUE()` |

## Analytical Workflow

**Raw data → Cleaning transformation → Cleaned output → Visual documentation**

1. **Raw data:** Three source datasets in CSV and TXT formats with formatting inconsistencies, mixed date types, irregular spacing, and unstructured text.
2. **Cleaning:** Excel formulas (Project 1 & 2) and Power Query (Project 3) applied to standardise fields, correct data types, and resolve structural issues.
3. **Cleaned output:** Three cleaned Excel workbooks in `Cleaned dataset/`.
4. **Visual documentation:** Before/after screenshots in `Images/` documenting each transformation.

## Methodology and Cleaning Decisions

### Project 1: Large-Scale Dataset Standardisation (Netflix Titles)

**Problem:** A high-volume Netflix dataset containing 8,807 records with formatting inconsistencies, data-type errors, and structural irregularities.

**Cleaning Decision:** Apply formula-based cleaning to standardise all fields while retaining all 8,807 records.

**Reasoning:** Formula-based cleaning is scalable for high-volume data and preserves every record; manual cleaning of 8,807 rows would be impractical and error-prone.

**Implementation:** Excel functions including `TRIM()`, `CLEAN()`, `SUBSTITUTE()`, `PROPER()`, and text-to-number conversion applied across all 12 columns.

**Evidence:** `Cleaned dataset/netflix_titles.xlsx`

**Observed Result:** All 8,807 records retained; 12 columns standardised with consistent data types.

**Limitation:** Claims of "100% record accuracy" and "100% formatting consistency" cannot be independently verified from the available evidence; they represent the project's quality target rather than a measured outcome.

### Project 2: CSV Date & Text Standardisation (Generic Sales)

**Problem:** A customer transaction dataset containing mixed date formats (MDY, DMY, ISO), inconsistent capitalization, and irregular spacing.

**Cleaning Decision:** Standardise all date fields to a uniform format and normalise text casing, with manual correction of invalid entries.

**Reasoning:** Mixed date formats prevent reliable time-based processing; a single consistent format enables downstream chronological analysis.

**Implementation:** Excel formulas including `PROPER()` for name casing, `TEXT()` and `DATEVALUE()` for date standardisation, `TRIM()` for spacing, plus manual correction of invalid date entries.

**Evidence:** `Cleaned dataset/messy_generic_sales_data.xlsx`

**Observed Result:** 100 records processed; dates standardised; text casing normalised.

**Limitation:** Claims of "85% processing time reduction" and "2.3% of records requiring manual validation" cannot be independently verified from the available evidence; these figures are not substantiated by project measurements and are therefore not presented as verified outcomes.

### Project 3: Raw Text Transformation to Structured Data (Unstructured Generic)

**Problem:** An unstructured plain-text file containing multiple delimiter types (pipes, tabs, spaces), no headers, and misaligned fields.

**Cleaning Decision:** Import into Power Query Editor, replace inconsistent delimiters with uniform commas, split text into distinct columns, and assign descriptive headers.

**Reasoning:** Power Query is better suited than Excel formulas for batch text parsing with multiple delimiter types and structural reorganisation.

**Implementation:** Power Query Editor — delimiter pattern analysis, symbol replacement, column splitting, header assignment, and manual reassignment of 23 misaligned values.

**Evidence:** `Cleaned dataset/raw_unstructured_generic_data_cleaned.xlsx`

**Observed Result:** Unstructured text transformed into a 7-column structured table; 23 misaligned values manually corrected.

**Limitation:** Text restructuring relies on delimiter pattern consistency; irregular formats may require additional validation beyond what was performed.

## Results and Key Findings

### Project 1 — Netflix Titles
- Records processed: 8,807
- Columns: 12
- Key cleaning: Text casing standardisation, symbol removal, text-to-number conversion, non-printable character elimination

### Project 2 — Generic Sales Data
- Records processed: 100
- Columns: 8
- Key cleaning: Date format standardisation (MDY/DMY/ISO → uniform), text casing normalisation, spacing correction, invalid date correction

### Project 3 — Unstructured Generic Data
- Records processed: 100 lines
- Output structure: 7-column table
- Key cleaning: Delimiter standardisation, field alignment correction (23 manual adjustments), header assignment

## Visual Documentation

All eight before/after images are preserved in the `Images/` directory:

| Project | Before Image | After Image |
|---|---|---|
| Project 1 (Netflix) | `Images/project1_before.png` | `Images/project1_after.png`, `Images/project1_after2.png` |
| Project 2 (Generic sales) | `Images/project2_before.png` | `Images/project2_after.png` |
| Project 3 (Unstructured text) | `Images/project3_before.png` | `Images/project3_after.png` |

Each image pair documents the transformation from raw/inconsistent format to clean/structured output.

## Business Implications

- **Standardised dates enable time-series analysis:** Converting mixed date formats to a single format allows reliable chronological processing and trend identification.
- **Consistent text casing eliminates duplicate categories:** Normalising names and categories prevents the same entity from appearing under multiple variants.
- **Structured text enables downstream integration:** Converting unstructured text into a 7-column table makes the data immediately usable for database import and analysis.
- **Formula-first approach scales:** Excel formulas provide a repeatable, auditable cleaning path for structured datasets of similar complexity.

## Data Integrity and Validation

- **Missing values:** Left blank rather than filled with placeholder values (e.g., "N/A" or "Unknown") to avoid introducing false information.
- **Duplicate handling:** Zero duplicate records reported for Project 1; this represents the project's quality target rather than an independently verified count.
- **Date validation:** Date ranges checked against logical business periods; invalid dates manually corrected.
- **Text standardisation:** `PROPER()` applied to categorical fields; `TRIM()` and `CLEAN()` used to remove spacing and non-printable characters.
- **Manual validation:** Critical fields verified by hand where automation could not reliably resolve inconsistencies (e.g., Project 3's 23 misaligned values).

## Limitations and Analytical Constraints

- **Unverified improvement claims:** The README's statements of "85% processing time reduction" and "2.3% of records requiring manual validation" cannot be confirmed from the available project files; no before/after timing measurements or validation logs are retained.
- **Netflix row count:** The README states "8,500+ rows"; the verified file contains 8,807 data rows (plus header).
- **Accuracy claims:** Statements of "100% data type corrections," "100% formatting consistency," and "zero missing values" for Project 1 represent quality targets rather than independently verified measurements.
- **Project 3 delimiter dependence:** The cleaning approach assumes consistent delimiter patterns; highly irregular formats may require additional validation not documented in the project.

## Skills Demonstrated

| Skill Category | Specific Competencies |
|---|---|
| **Data Cleaning** | Text standardisation, symbol removal, spacing correction, non-printable character elimination |
| **Data Validation** | Missing-value checks, duplicate detection, date-range validation, manual verification |
| **Excel Formulas** | `TRIM()`, `CLEAN()`, `SUBSTITUTE()`, `PROPER()`, `TEXT()`, `DATEVALUE()`, `COUNTIF()`, `IF()` |
| **Power Query** | Delimiter splitting, batch text parsing, schema definition, column header assignment |
| **Data Transformation** | Unstructured-to-structured conversion, date-format normalisation, text-casing consistency |
| **Business Intelligence** | Preparing analysis-ready datasets for downstream reporting and visualisation |

## Repository Structure

```text
Multi-Data-Cleaning-project-using-Forms-And-Power-Query/
│
├── Raw dataset/
│   ├── netflix_titles - uncleaned.csv          # Raw Netflix titles (8,807 rows, 12 columns)
│   ├── messy_generic_sales_data - Copy.csv     # Raw generic sales data (100 rows, 8 columns)
│   └── raw_unstructured_generic_data - Copy.txt  # Raw unstructured text (100 lines)
│
├── Cleaned dataset/
│   ├── netflix_titles.xlsx                     # Cleaned Netflix titles (Project 1 output)
│   ├── messy_generic_sales_data.xlsx           # Cleaned generic sales data (Project 2 output)
│   └── raw_unstructured_generic_data_cleaned.xlsx  # Cleaned structured data (Project 3 output)
│
├── Images/
│   ├── banner.png                              # Project banner
│   ├── project1_before.png / project1_after.png / project1_after2.png
│   ├── project2_before.png / project2_after.png
│   └── project3_before.png / project3_after.png
│
├── README.md
└── LICENSE                                     # MIT License
```

## Reproducibility

**Requirements:** Microsoft Excel with Power Query support.

**To inspect the cleaning workflow:**
1. Open each `Cleaned dataset/*.xlsx` workbook to review the cleaned output.
2. Compare against the corresponding `Raw dataset/` source file to observe transformations.
3. View the `Images/` before/after screenshots for visual documentation of each cleaning step.

**Note:** The original Excel formulas and Power Query steps applied during cleaning are embedded in the workbooks but are not separately documented as text scripts. Reproduction requires opening the workbooks in Excel and reviewing applied steps.

## License

The code and documentation in this repository are released under the [MIT License](LICENSE). Third-party datasets remain subject to their applicable source terms; this license does not grant redistribution rights over third-party data.