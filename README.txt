# 📄 Peer Reviews in NLP: Content Analysis

This repository contains code and data processing workflows for analysing the **content of peer reviews** in the field of Natural Language Processing (NLP). The project focuses on identifying **recurring criticism and praise** in scientific reviews to better understand evaluation patterns in academic publishing.

---

## 📌 Project Overview

This project addresses the following research questions:

1. **Which aspects of scientific work are repeatedly criticised in peer reviews?**
2. **Which aspects are repeatedly highlighted positively?**

The analysis is conducted on NLP-related peer reviews to provide domain-specific insights.

---

## 📊 Dataset: PeerRead

The project uses the **PeerRead dataset** which contains peer reviews from major NLP conferences.

* Source: [https://github.com/allenai/PeerRead](https://github.com/allenai/PeerRead)
* Conferences included:

  * ACL 2017
  * CoNLL 2016
  * ICLR 2017
  *(NIPS excluded due to licensing and computational constraints)*

### Data Characteristics

* Reviews stored as JSON files
* Hierarchical structure (paper → metadata → reviews)
* Extracted dataset:

  * **7,584 individual reviews**

### Notable Data Issues

* LaTeX commands and formatting artifacts
* Inconsistent spacing and line breaks
* Embedded scoring criteria (e.g., `ISMETAREVIEW`)
* Recurring words coming from system interactions like anonreview, date or conference name

---

## ⚙️ Data Processing Pipeline

All preprocessing was implemented in **Python (Jupyter Notebook)** using:

* pandas
* re (RegEx)
* nltk
* gensim

### Key Steps

#### 1. Data Extraction

* Flatten hierarchical JSON structure
* Extract individual review texts into a dataframe

#### 2. Cleaning

* Remove LaTeX commands and formatting artifacts
* Normalise spacing and punctuation
* Filter irrelevant metadata

#### 3. Adjective Extraction & Annotation

* Tokenisation + POS tagging using NLTK

* Extract adjectives and manually classify into:

  * pos (positive)
  * neg (negative)
  * non (non-evaluative)
  * both (context-dependent)
  * false (incorrect tagging)

* Final annotated adjectives: **4,620**

#### 4. Sentence Extraction

* Extract sentences containing evaluative adjectives
* Build corpora:

  * Positive sentences: ~12,757
  * Negative sentences: ~3,630

#### 5. Text Normalisation (for topic modelling)

* Tokenisation
* Lemmatisation
* Stemming
* Stopword removal
* Filtering short tokens (< 3 characters)

---

## 🔍 Analysis Methods

Two complementary approaches were applied:

### 1. Topic Modelling (LDA)

Latent Dirichlet Allocation (LDA) was used to identify recurring themes.

#### Models Trained

* BOW (Positive)
* BOW (Negative)
* TF-IDF (Positive)
* TF-IDF (Negative)

#### Workflow

* Create dictionary and corpus
* Filter high-frequency noise terms
* Convert to:

  * Bag-of-Words (BOW)
  * TF-IDF representations
* Train LDA models using `gensim`

#### Output

* Topic-word distributions
* Top sentences per topic

---

### 2. Keyword Extraction (YAKE!)

Keyword extraction was performed using the **YAKE!** algorithm.

#### Configuration

* n-gram size: 3
* Deduplication thresholds:

  * 0.1
  * 0.3
  * 0.5

#### Output

* Positive corpus: 188 keywords
* Negative corpus: 177 keywords

#### Post-processing

* Manual categorisation of keywords by: which aspect of the scientific work is targeted by the feedback

---

## 📁 Repository Structure

```
├── Reviews_Data/						# Raw dataset
├── adjectives.txt						# Adjective list
├── Analysis_KeywordExtraction.ipynb	# Keyword extraction and analysis script
├── Analysis_LDA.ipynb					# LDA and analysis script
├── cleaned_data.txt					# cleaned reviews
├── keywords_xx.txt						# keyword lists
├── Script_Final project.ipynb			# script of data processing
├── sentences_xx.txt					# sentence lists
├── README.md							# Project documentation
```



## Contact

For questions or contributions, please open an issue or reach out via GitHub.
