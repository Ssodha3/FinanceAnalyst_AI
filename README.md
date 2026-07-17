# FinanceAnalyst_AI: AI Powered Financial Transactions & Fraud Analytics

> An AI analyst that turns plain-English business questions into SQL, runs them against a 500K-row financial transactions database, and returns a results table, an auto-generated chart, and a written insight - no SQL required.

## What is FinanceAnalyst_AI?

FinanceAnalyst_AI is self-serve reporting tool I build professionally - translating vague stakeholder questions into structured SQL logic, standardizing KPI definitions, and cutting manual report turnaround. Here it's applied to a financial fraud-detection dataset to demonstrate the same workflow in a finance/insurance context.

Ask something like "What is the total transaction volume by transaction type?" and get back:

- The exact SQL query generated
- A results table
- An auto-selected chart (bar, line, or pie depending on the shape of the data)
- AI-generated data insights
- Downloadable results (CSV and Excel)

## Project Structure
```
FinanceAnalyst_AI/
  notebooks/
    t2s_training.ipynb             fine-tuning
    FinanceAnalyst_AI.ipynb            Main Gradio application
  database/
    README.md                    Database schema documentation
```

## Tech Stack

Python · SQLite · Gradio · Plotly · Pandas · Hugging Face Transformers · Unsloth (4-bit quantized inference)


**Model on HuggingFace:** [ssodha3/text2sql-llama3-qlora](https://huggingface.co/ssodha3/text2sql-llama3-qlora)

**Dataset on HuggingFace:** [ssodha3/la-metro-bikeshare-2024](https://huggingface.co/datasets/ssodha3/la-metro-bikeshare-2024)

**Text2SQL Training Dataset:** [ssodha3/text2sqldata](https://huggingface.co/datasets/ssodha3/text2sqldata)

## Example Queries

-What is the total transaction volume by transaction type?
-How many transactions were flagged as fraud?
-Which accounts sent the most money overall?
-What is the average transaction amount by hour of day?
-Which transaction type has the highest fraud rate?

## How to Run

This runs on Google Colab (free T4 GPU tier is enough)
1: Open notebooks/analyst_app_finance.ipynb in Colab
2: Runtime → Change runtime type → T4 GPU
3: Run all cells top to bottom
4: The last cell prints a public Gradio link — open it and start asking questions


First run downloads the dataset (~500MB) and model (~5GB); both are cached after that.

## Architecture
```
User Question (plain English)
        |
Fine-tuned model (Text-to-SQL)
        |
SQL Query generated
        |
SQLite Database
        |
Results + Chart + AI Insight
```

## Author

**Shyama Sodha**

[![HuggingFace](https://img.shields.io/badge/HuggingFace-ssodha3-yellow)](https://huggingface.co/ssodha3)
[![GitHub](https://img.shields.io/badge/GitHub-Ssodha3-black)](https://github.com/Krupa1420)
