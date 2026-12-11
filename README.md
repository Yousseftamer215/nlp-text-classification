# NLP Text Representations: BoW, N-grams and TF-IDF

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) ![NLP-BoW · TF--IDF](https://img.shields.io/badge/NLP--BoW%20·%20TF----IDF-4B8BBE?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A comparison of classic text representation techniques on three public datasets. Each notebook builds the representations from scratch and with scikit-learn, then discusses which one carries the most information for the task.

| Notebook | Dataset | Task |
|---|---|---|
| `NLP_7th_Mini_Project_SMS_Spam.ipynb` | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) | Spam vs. ham |
| `NLP_7th_Mini_Project_Rotten_Tomatoes.ipynb` | [Cornell Movie Review Polarity](https://www.cs.cornell.edu/people/pabo/movie-review-data/) | Review sentiment |
| `NLP_7th_Mini_Project_Sentiment_Labelled_Sentences.ipynb` | [UCI Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences) | Sentence sentiment |

## What each notebook covers
1. Downloading and loading the dataset (done automatically)
2. Text preprocessing (normalisation, tokenisation, stop-word handling)
3. Vocabulary building and one-hot word vectors
4. Unigram Bag-of-Words document-term matrix
5. Bigram Bag-of-Words document-term matrix
6. TF-IDF representation
7. Comparison: BoW vs. TF-IDF, what bigrams capture, and which works best

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```
The notebooks download their datasets on first run.

## Tech stack
Python · pandas · NumPy · scikit-learn

## Author

**Youssef Tamer Faisal** — AI & Data Science, AASTMT
[LinkedIn](https://www.linkedin.com/in/youssef-tamer-812b162b5/) · [GitHub](https://github.com/Yousseftamer215)

## License

Released under the [MIT License](LICENSE).
