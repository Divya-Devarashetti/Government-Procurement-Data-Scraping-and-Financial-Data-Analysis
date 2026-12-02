# Government Procurement Data Scraping and Financial Data Analysis

## Project Overview

This project uses Python libraries to collect, process, analyze, and visualize information from multiple government procurement and international development websites.

It also demonstrates Natural Language Processing (NLP) using spaCy for Named Entity Recognition (NER) and financial time-series analysis using historical Google stock market data.

## Objectives

- Extract website content using Python web scraping techniques.
- Collect information from government procurement and development project websites.
- Process and analyze text using BeautifulSoup.
- Identify named entities using spaCy NLP.
- Retrieve historical Google stock market data using Quandl.
- Perform financial data analysis using Pandas and NumPy.
- Visualize stock prices, trading volume, and price changes using Matplotlib.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- spaCy
- Pandas
- NumPy
- Quandl
- Matplotlib
- Jupyter Notebook

## Project Modules

### 1. Web Scraping

Used Requests and BeautifulSoup to retrieve website content from:

- World Bank Projects
- SAM.gov
- Open Contracting
- TED Europe
- OpenTender
- California Department of General Services
- Florida Department of Management Services
- Texas Comptroller
- Texas Department of Transportation
- Asian Development Bank
- African Development Bank
- Asian Infrastructure Investment Bank
- Florida Department of Transportation

### 2. Natural Language Processing (NLP)

Used spaCy's English language model (`en_core_web_sm`) to perform Named Entity Recognition.

Tasks include:
- Extracting named entities from text.
- Identifying entity labels such as organizations.
- Visualizing entities using spaCy displaCy.
- Creating and assigning custom entity spans.

### 3. Financial Data Analysis

Used Quandl to retrieve historical Google stock data.

Analysis includes:
- Viewing historical stock records.
- Removing unnecessary columns.
- Analyzing trading volume.
- Monthly resampling and average calculations.
- Calculating stock price differences.
- Calculating percentage changes in closing prices.
- Visualizing historical stock trends.

## Python Libraries

```bash
pip install requests beautifulsoup4 spacy pandas numpy matplotlib quandl jupyter
```

Download the spaCy English language model:

```bash
python -m spacy download en_core_web_sm
```

## How to Run the Project

1. Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory.

3. Install the required dependencies.

```bash
pip install -r requirements.txt
```

4. Download the spaCy model.

```bash
python -m spacy download en_core_web_sm
```

5. Open the Jupyter Notebook.

```bash
jupyter notebook
```

6. Run the notebook cells sequentially.

## Expected Outputs

- Extracted website text.
- Named entity extraction results.
- Entity visualization.
- Historical stock price analysis.
- Monthly trading volume charts.
- Stock price change visualizations.

## Applications

- Government procurement information collection.
- Text processing and NLP.
- Named Entity Recognition.
- Financial data analysis.
- Time-series data visualization.

## Author

DIVYA DEVARASHETTI

Python Developer | Data Science | NLP | Web Scraping | Data Analysis





