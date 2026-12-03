# Hate Speech Detection on Social Media Using Data Science (Omdena School)

Coursework from the Omdena School course *Hate Speech Detection*: two written NLP assignments and a notebook that scrapes speech transcripts and prepares them for text classification.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## About

I took this Omdena School course in November 2021. The repository holds my submitted written assignments and the hands-on notebook. In the notebook I collect political speech transcripts from the web, clean them and turn them into feature vectors, which is the groundwork for a hate speech classifier.

## Repository at a glance

| | |
|---|---|
| Created | November 24, 2021 |
| Last commit | December 7, 2021 |
| Commits | 4 |
| Main language | Jupyter Notebook (Python) |
| License | Apache-2.0 |
| Status | Archived learning project, no longer maintained |

## What's inside

| File | What it is |
|---|---|
| `Data_Exploration_and_Text_Extraction.ipynb` | Scrapes Donald Trump speech transcripts from rev.com with `requests` and BeautifulSoup, explaining in its introduction why that source was chosen for hate speech work. It loads the transcripts into a pandas DataFrame and cleans them (regex, NLTK stopword removal, Porter stemming). It then splits train and test sets and converts the text to TF-IDF vectors, and also demonstrates binary bag-of-words encoding by hand and with `CountVectorizer`. |
| `ASSIGNMENT #2  ARMIELYN C. OBINGUAR.pdf` | Written assignment (Nov 21 to 25, 2021): structured vs. semi-structured vs. unstructured data, NLP libraries for the local language, and the limits of binary encoding and bag-of-words. |
| `ASSIGNMENT #3 ARMIELYN OBINGUAR .pdf` | Written assignment (Nov 23 to 25, 2021): stemming vs. lemmatization, overfitting vs. underfitting, and extra text-cleaning steps. |
| `LICENSE` | Apache License 2.0 |

**Note:** The notebook stops at feature extraction; it does not train or evaluate a classifier. Its scraping cells depend on the layout rev.com had in 2021 and may no longer work.

## Topics covered

- Web scraping with `requests` and BeautifulSoup
- Text cleaning: regex, stopword removal, stemming (NLTK)
- Train/test splitting with scikit-learn
- Feature extraction: binary encoding, bag-of-words (`CountVectorizer`) and TF-IDF (`TfidfVectorizer`)
- Course theory: data types, stemming vs. lemmatization, model fit

## Getting started

```bash
pip install pandas numpy matplotlib requests beautifulsoup4 nltk scikit-learn
jupyter notebook Data_Exploration_and_Text_Extraction.ipynb
```

The notebook downloads the NLTK stopwords corpus when it runs.

## Commit history

- **Nov 24, 2021:** Repository created; uploaded assignments #2 and #3.
- **Dec 7, 2021:** Added the data exploration and text extraction notebook.

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
