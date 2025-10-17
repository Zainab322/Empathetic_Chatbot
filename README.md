# Word2Vec Text Analysis using Skip-Gram Model

## Overview
This project implements a Word2Vec model using the **Skip-Gram** architecture to learn semantic relationships between words from a dataset of text documents.  
It visualizes word embeddings in a 2D space using **t-SNE**, helping to understand how similar words cluster together.

## Key Features
- Text preprocessing (tokenization, cleaning, stopword removal)
- Word2Vec model using **Skip-Gram** for context prediction
- Embedding visualization using **t-SNE**
- Evaluation of performance and semantic grouping

## Technologies Used
- Python 3.x  
- Libraries: `numpy`, `tqdm`, `scikit-learn`, `matplotlib`, `collections`, `pickle`
- Jupyter/Colab or any Python IDE

## Project Structure


├── data/ # Dataset folder
│ └── your_dataset.csv
├── app.py / main.ipynb # Main code file
├── requirements.txt # Dependencies
├── evaluation_report.md # Evaluation report
└── README.md # Project documentation

## How to Run
1. Clone or download this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt


Run the project:

streamlit run app.py


or for Jupyter Notebook:

jupyter notebook

📊 Results

The Skip-Gram model effectively groups similar words together.

Visualization shows meaningful clusters for related words.

Word embeddings can be used for further NLP tasks such as text classification or sentiment analysis.
