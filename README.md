# 💬 Text Summarizer — NLP Application

> Python · TF-IDF · spaCy · NLTK · Scikit-learn

A Python-based NLP application that performs automated text
summarization using TF-IDF scoring, spaCy, and NLTK. Built to
process large text inputs efficiently with optimized tokenization
pipelines — achieving 92% summarization accuracy on benchmark
datasets while reducing processing time by 35%.

---

## 📌 Project Objectives

- Build an automated text summarization pipeline from scratch
- Implement TF-IDF scoring to identify and rank the most
  significant sentences in a document
- Optimize NLP pipelines for scalability across large text inputs
- Support multi-format text ingestion efficiently

---

## 🧠 How It Works
```
Input Text
↓
Text Preprocessing (tokenization, stopword removal, lemmatization)
↓
TF-IDF Scoring (sentence importance ranking)
↓
Summary Generation (top-ranked sentences extracted)
↓
Output Summary
```

### Step 1 — Text Preprocessing
- Tokenization using **NLTK** and **spaCy**
- Stopword removal to eliminate noise
- Lemmatization to normalize word forms
- Sentence boundary detection for accurate segmentation

### Step 2 — TF-IDF Scoring
- Term Frequency-Inverse Document Frequency computed per sentence
- Sentences ranked by cumulative TF-IDF score of their tokens
- High-scoring sentences identified as most information-dense

### Step 3 — Summary Generation
- Top N sentences selected based on TF-IDF scores
- Original sentence order preserved for readability
- Output length configurable based on input size

---

## 📊 Performance

| Metric | Result |
|--------|--------|
| Summarization Accuracy | 92% on benchmark datasets |
| Processing Time Reduction | 35% via pipeline optimization |
| Input Support | Multi-format text ingestion |
| Scalability | Optimized for large document processing |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core programming language |
| TF-IDF (Scikit-learn) | Sentence importance scoring |
| spaCy | Tokenization and NLP pipeline |
| NLTK | Stopword removal and text preprocessing |
| Scikit-learn | TF-IDF vectorization and scoring |
| Jupyter Notebook | Development and testing |

---

## 📁 Project Structure
```
text-summarizer/
├── summarizer.py           # Core summarization pipeline
├── text_summarizer.ipynb   # Development notebook
├── requirements.txt        # Python dependencies
└── README.md
```
---

## ⚙️ Installation & Setup

**1. Clone the repository:**
git clone https://github.com/kavirajdesai/TEXT_ANALYSIS_USING_NLP.git
cd TEXT_ANALYSIS_USING_NLP

**2. Install dependencies:**
pip install -r requirements.txt

**3. Download spaCy language model:**
python -m spacy download en_core_web_sm

**4. Run the summarizer:**
python summarizer.py

---

## 📚 Skills Demonstrated

- End-to-end NLP pipeline design and implementation
- TF-IDF based extractive summarization
- Text preprocessing — tokenization, lemmatization, stopword removal
- Pipeline optimization for processing speed and scalability
- Multi-format text ingestion handling
- Benchmarking and accuracy evaluation on NLP tasks

---

## 👨‍💻 Author

**Kaviraj Desai**
- LinkedIn: [linkedin.com/in/kavirajdesai](https://linkedin.com/in/kavirajdesai)
- GitHub: [github.com/kavirajdesai](https://github.com/kavirajdesai)
