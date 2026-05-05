# Multi-Class News Headline Classification

A comparative study of news topic classification using various preprocessing techniques, word representations, and deep learning architectures. This project classifies headlines into four categories: **Science & Technology**, **Business**, **Sports**, and **World News**.

## Project Overview
This repository contains the full pipeline for training and evaluating 27 different model configurations. We benchmark traditional machine learning (Logistic Regression), deep feed-forward networks (DNN), and recurrent architectures (RNN, GRU, LSTM, Bi-LSTM, Bi-GRU) against a fine-tuned BERT-Base model.

### Key Results
- **Overall Best Model:** BERT-Base on raw text (Macro-F1: **0.9376**)
- **Best Non-Transformer Model:** Bidirectional GRU (Macro-F1: **0.9214**)
- **Key Insight:** While BERT handles raw HTML noise perfectly, classical and recurrent models require optimized preprocessing (Lemmatization) to reach peak performance.

## Project Structure
- `News_Headline_Classification.ipynb`: Complete Jupyter Notebook containing EDA, preprocessing pipelines, model training, and evaluation.
- `report/`: LaTeX source and plots for the IEEE-format final report.
- `Training_data_3.csv`: Training dataset (~102k samples).
- `Test_data.csv`: Balanced test dataset (~12k samples).

## How to Run
1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install tensorflow torch transformers scikit-learn pandas matplotlib seaborn gensim nltk
   ```
3. Open `News_Headline_Classification.ipynb` and run the cells sequentially.

## Authors
- **Imtiaz Hossain** (ID: 23101137)
- **Md Saidul Islam Apu** (ID: 21301668)

## License
This project was completed as part of the CSE440 Lab at BRAC University.
