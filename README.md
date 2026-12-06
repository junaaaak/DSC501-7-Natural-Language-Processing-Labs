# Natural Language Processing and Language Models: Lab Work

Lab exercises for **DSC501-7: Natural Language Processing and Language Models**, taken in the 7th semester of the BSc (Honours) in Data Science and Mathematics at CHRIST (Deemed to be University), 2026.

The labs start with regular expressions and end with a complete NLP application and prompt engineering. Along the way they cover text EDA, POS tagging and NER, word sense disambiguation, sparse and dense vector representations, and information retrieval. Each lab is a Jupyter notebook (originally run on Google Colab) with its outputs saved, so you can read the results on GitHub without running anything.

The full problem statements for every lab are in [docs/Lab_Exercises.md](docs/Lab_Exercises.md).

## Contents

| # | Lab | Topics | Key libraries |
|---|-----|--------|---------------|
| 01 | [Regular Expressions](Lab01_Regular_Expressions/Lab01_Regular_Expressions.ipynb) | Character classes, quantifiers, anchors, substitution; text cleaning; extracting handles and hidden messages | `re` |
| 02 | [Text EDA](Lab02_Text_EDA/Lab02_Text_EDA.ipynb) | Data understanding, text statistics, cleaning, tokenisation, stop-word and frequency analysis, word clouds | `pandas`, `nltk`, `matplotlib`, `wordcloud` |
| 03 | [POS Tagging and NER](Lab03_POS_Tagging_and_NER/Lab03_POS_Tagging_and_NER.ipynb) | Counting POS categories, POS analysis of a Wikipedia article, named entity recognition on news text, POS compared with NER | `nltk`, `wikipedia`, `beautifulsoup4` |
| 04 | [Word Sense Disambiguation](Lab04_Word_Sense_Disambiguation/Lab04_Word_Sense_Disambiguation.ipynb) | The Lesk algorithm with WordNet, disambiguating a paragraph, measuring WSD accuracy | `nltk` (WordNet) |
| 05 | [Vectorization](Lab05_Vectorization/Lab05_Vectorization.ipynb) | Bag-of-words with `CountVectorizer`, TF-IDF, vectorising a résumé, Count compared with TF-IDF | `scikit-learn`, `pymupdf` |
| 06 | [Word2Vec and PMI](Lab06_Word2Vec_and_PMI/Lab06_Word2Vec_and_PMI.ipynb) | Pointwise mutual information for bigrams, Word2Vec similarity, comparing TF-IDF, PMI and Word2Vec | `gensim`, `nltk`, `scikit-learn` |
| 07 | [Information Retrieval with TF-IDF](Lab07_Information_Retrieval_TF-IDF/Lab07_Information_Retrieval_TF-IDF.ipynb) | Top-k retrieval, the effect of stop words, cosine similarity and Euclidean distance worked by hand, a TF-IDF search engine | `scikit-learn` |
| 08 | [IR Evaluation and Dense Vectors](Lab08_IR_Evaluation_and_Dense_Vectors/Lab08_IR_Evaluation_and_Dense_Vectors.ipynb) | Accuracy, precision, recall and F1; comparing two IR systems; dense-vector retrieval with Word2Vec | `gensim`, `numpy`, `scikit-learn` |
| 09 | [NLP Application: Semantic Reads](Lab09_NLP_Application_Semantic_Reads/SemanticReads.ipynb) | A book recommendation system that combines TF-IDF content similarity with popularity and rating signals | `pandas`, `scikit-learn`, `seaborn` |
| 10 | [Prompt Engineering](Lab10_Prompt_Engineering/Lab10_Creative_Text_Generation_Using_Different_Prompts.pdf) | Story and poetry generation with basic, specific and role-based prompts; a scoring rubric; the SMART prompt framework | ChatGPT (PDF report) |

## Featured project: Semantic Reads (Lab 9)

Semantic Reads recommends books similar to a given title. It turns book metadata (title, author, publisher) into TF-IDF vectors and ranks candidates by cosine similarity. It also uses user ratings and book popularity to make the recommendations more relevant. The notebook covers the whole pipeline: data quality checks, EDA, cleaning, merging the datasets, NLP preprocessing, vectorisation, the recommendation engine and the final conclusions.

## Running the notebooks

```bash
git clone <this-repo-url>
cd DSC501-7-Natural-Language-Processing-Labs
pip install -r requirements.txt
jupyter notebook
```

Some notebooks download NLTK resources the first time they run, such as `punkt`, `stopwords`, `wordnet` and `averaged_perceptron_tagger`. Lab 3 also needs internet access to fetch a Wikipedia article.

### Datasets

The notebooks were run on Google Colab, so they read their data from `/content/...`. **Datasets are not included in this repository.** To re-run these notebooks, put the files below next to the notebook and update the path in the loading cell:

| Lab | Files | Source |
|-----|-------|--------|
| 02 | `ai_feedback_dataset.csv`, `financial_news_dataset.csv` | Workshop feedback dataset; financial news headlines dataset |
| 05 | A résumé PDF | Any PDF works |
| 09 | `Books.csv`, `Ratings.csv`, `Users.csv` | Book-Crossing dataset (available on Kaggle as the *Book Recommendation Dataset*) |

All the other labs use text defined inside the notebook.

## Repository structure

```
.
├── Lab01_Regular_Expressions/
├── Lab02_Text_EDA/
├── Lab03_POS_Tagging_and_NER/
├── Lab04_Word_Sense_Disambiguation/
├── Lab05_Vectorization/
├── Lab06_Word2Vec_and_PMI/
├── Lab07_Information_Retrieval_TF-IDF/
├── Lab08_IR_Evaluation_and_Dense_Vectors/
├── Lab09_NLP_Application_Semantic_Reads/
├── Lab10_Prompt_Engineering/
├── docs/
│   └── Lab_Exercises.md      # problem statements for every lab
├── requirements.txt
└── README.md
```
