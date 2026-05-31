# LLM Benchmark Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Shira2299/LLM-Benchmark-Analysis/blob/main/analysis.ipynb)

A data analysis project that explores and compares Large Language Model (LLM) performance across multiple benchmarks, providers, and pricing tiers.

## Overview

This project analyzes a global dataset of LLM models, examining their benchmark scores, API costs, and characteristics to uncover insights about the current AI landscape.

## Dataset

The dataset (`global_llm_benchmark_dataset_models.csv`) contains information about various LLM models including:

- **Model metadata:** model name, provider, release date, open-source status
- **Benchmark scores:** MMLU, GSM8K, HumanEval
- **API pricing:** input and output cost per 1K tokens (USD)
- **Technical specs:** context window size

## Analysis Pipeline

The Jupyter notebook (`analysis.ipynb`) follows a structured workflow:

### 1. Data Cleaning
- Null value assessment and handling
- Removal of records with missing model names
- Date parsing for time-based analysis

### 2. Feature Engineering
- **Cost Efficiency** — calculated as `mmlu_score / (api_input_cost + api_output_cost)`, representing "intelligence per dollar"
- **Large Context Flag** — boolean indicator for models with context window ≥ 128K tokens

### 3. Data Analysis
- Descriptive statistics across all benchmarks
- Average intelligence (MMLU) grouped by provider
- Open Source vs. Closed Source performance comparison
- Market share analysis (models per provider)

### 4. Visualizations
- **Bar Chart:** Average MMLU score by provider
- **Scatter Plot:** Cost vs. performance relationship
- **Box Plot:** Score distribution for open vs. closed source models
- **Correlation Heatmap:** Relationships between benchmarks, cost, and efficiency

## Key Research Questions

1. What are the average, minimum, and maximum scores across all models?
2. Which AI provider has the highest average intelligence score?
3. Does being open source affect cost efficiency or performance?
4. Does paying more for an API guarantee a smarter model?

## Requirements

```
pandas
matplotlib
seaborn
scikit-learn
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/LLM-Benchmark-Analysis.git
   cd LLM-Benchmark-Analysis
   ```

2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn
   ```

3. Open and run the notebook:
   ```bash
   jupyter notebook analysis.ipynb
   ```

## Project Structure

```
├── README.md
├── analysis.ipynb                          # Main analysis notebook
└── global_llm_benchmark_dataset_models.csv # Source dataset
```

## License

This project is for educational and research purposes.
