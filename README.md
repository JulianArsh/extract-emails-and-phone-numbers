# Extract Emails and Phone Numbers Using Python Regular Expressions

# Extract Emails and Phone Numbers Using Python Regular Expressions

## Project Overview

This project demonstrates how to extract email addresses and phone numbers from unstructured text using Python regular expressions (Regex).

The project extends the original extraction exercise into a broader Natural Language Processing (NLP) workflow involving text preprocessing, tokenisation, frequency analysis, contact information cleaning, validation, data consolidation, exploratory data analysis, and data quality assessment.

The main objective is to transform unstructured text into structured contact information that can be analysed and prepared for further use.

## Project Objectives

The project aims to:

- Extract email addresses from unstructured text using regular expressions.
- Extract phone numbers using regular expressions.
- Clean unwanted punctuation from extracted email addresses.
- Identify the character positions of extracted email addresses.
- Perform text tokenisation and word frequency analysis.
- Identify and remove common English stopwords.
- Analyse email usernames and domain distributions.
- Examine and standardise phone number formats.
- Validate the structure of extracted contact information.
- Consolidate extracted contacts into a pandas DataFrame.
- Perform exploratory data analysis and visualisation.
- Assess the quality and consistency of the final dataset.

## Technologies and Libraries

The project uses the following Python tools and libraries:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| `re` | Regular expressions, pattern matching, and text processing |
| `collections.Counter` | Word and email domain frequency analysis |
| `pandas` | Data manipulation and DataFrame creation |
| `matplotlib` | Data visualisation |

## Project Workflow

The project follows these major stages:

1. **Library Import and Text Loading:** Import the required libraries and load the source text file.
2. **Contact Extraction:** Extract email addresses and phone numbers using regular expressions.
3. **Text Cleaning:** Remove unwanted punctuation and standardise extracted contact information.
4. **Text Analysis:** Perform tokenisation, word frequency analysis, stopword removal, and token classification.
5. **Email Analysis:** Separate email usernames and domains and examine domain frequencies.
6. **Phone Number Analysis:** Examine phone number formatting characteristics and standardise extracted numbers.
7. **Validation:** Apply structural validation patterns to the extracted email addresses and phone numbers.
8. **Data Consolidation:** Organise the cleaned contact information into a pandas DataFrame.
9. **Exploratory Data Analysis:** Visualise email domain distribution and phone number formatting characteristics.
10. **Data Quality Assessment:** Check missing values, duplicates, structural validity, and preservation of phone number digits.

## Key Results and Findings

The analysis produced the following results:

### 1. Contact Information Extraction

| Extracted Information | Total |
|---|---:|
| Email addresses | 8 |
| Phone numbers | 9 |
| Total contact entries | 17 |

### 2. Text Analysis

| Metric | Result |
|---|---:|
| Total word tokens | 234 |
| Unique word tokens | 149 |
| Tokens removed through stopword removal | 9 |
| Tokens remaining after stopword removal | 225 |
| Alphabetic tokens after filtering | 190 |
| Non-alphabetic tokens after filtering | 35 |

### 3. Email Domain Analysis

Five unique email domains were identified.

| Email Domain | Frequency |
|---|---:|
| hotmail.com | 2 |
| mac.com | 2 |
| optonline.net | 2 |
| aol.com | 1 |
| yahoo.com | 1 |

The domains `hotmail.com`, `mac.com`, and `optonline.net` were the most frequent, each appearing twice.

### 4. Phone Number Formatting Analysis

| Formatting Characteristic | Frequency |
|---|---:|
| Plus signs | 5 |
| Parentheses | 6 |
| Hyphens | 5 |
| Spaces | 6 |

Parentheses and spaces were the most frequently observed formatting characteristics.

### 5. Validation and Data Quality Assessment

| Quality Check | Result |
|---|---:|
| Extracted email addresses | 8 |
| Extracted phone numbers | 9 |
| Missing email values | 1 |
| Missing phone values | 0 |
| Duplicate email addresses | 0 |
| Duplicate phone numbers | 0 |
| Structurally valid emails | 8 |
| Structurally valid phone numbers | 9 |
| Phone digit preservation | True |

All extracted email addresses and phone numbers passed the implemented structural validation patterns.

The single missing email value in the consolidated dataset resulted from combining eight email addresses with nine phone numbers.

## Data Visualisations

The project includes two visualisations:

1. **Email Domain Distribution:** A bar chart comparing the frequency of the five extracted email domains.
2. **Phone Number Formatting Characteristics:** A bar chart comparing the occurrence of plus signs, parentheses, hyphens, and spaces.

These visualisations help communicate patterns identified during exploratory data analysis.

## Key Python Concepts Demonstrated

This project demonstrates practical application of:

- Regular expressions and pattern matching.
- String manipulation and text cleaning.
- Python list comprehensions.
- `re.findall()` and `re.finditer()`.
- Word tokenisation.
- Frequency distributions using `Counter`.
- Stopword identification and removal.
- Email and phone number structural validation.
- DataFrame creation and inspection using pandas.
- Data visualisation using Matplotlib.
- Data quality checks.

## Project Limitations

Several limitations should be considered:

- Regular expressions may not capture every possible email address or phone number format.
- Structural validation does not confirm whether an email inbox exists or a phone number is active.
- The stopword list was manually selected and does not include every possible English stopword.
- The source text may not represent all real-world contact information formats.
- The consolidated dataset contains one missing email value because the extracted lists have different lengths.

## How to Run the Project

### Requirements

Install the required external libraries:

```bash
pip install pandas matplotlib
```

The `re` and `collections` modules are included in Python's standard library.

### Running the Notebook

1. Open the project notebook in Jupyter Notebook, JupyterLab, or DataCamp DataLab.
2. Ensure the source `.txt` file is available in the working environment.
3. Update the filename in the file-loading code to match the actual text file.
4. Run the notebook cells sequentially.
5. Review the extraction results, analysis, visualisations, and validation outputs.

## Conclusion

This project successfully demonstrates how Python regular expressions and NLP techniques can be used to extract, clean, analyse, and organise contact information from unstructured text.

The extraction process identified eight email addresses and nine phone numbers. Additional analysis provided insights into word frequencies, email domain distributions, and phone number formatting patterns.

The final dataset was consolidated into a structured pandas DataFrame and passed the implemented structural validation and data quality checks.

Overall, the project provides practical experience in text processing, information extraction, data cleaning, exploratory data analysis, and data validation using Python.

---

**Project Category:** Natural Language Processing (NLP) / Text Mining / Information Extraction

**Language:** Python

**Repository Contents:** Jupyter Notebook, source text file, and README documentation (as applicable).
