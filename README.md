# 📄 Document Similarity Search using NLP

A beginner-friendly Natural Language Processing (NLP) project that demonstrates how to compare text documents using **Bag of Words (BoW)**, **TF-IDF**, and **Cosine Similarity**.

This project converts text documents into numerical vectors and identifies the most similar document for a user's search query.

---

## 📌 Project Objective

The goal of this project is to build a simple document search system that:

- Stores multiple text documents
- Converts text into numerical vectors
- Accepts a user query
- Calculates document similarity
- Returns the most relevant document

---

## 🚀 Features

- 📄 Create a dataset of text documents
- 🔢 Text Vectorization using **Bag of Words**
- 📊 Text Vectorization using **TF-IDF**
- 📐 Document comparison using **Cosine Similarity**
- 🔍 User query search
- ✅ Returns the most similar document with its similarity score
- 🔄 Interactive search until the user exits

---

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

---

# 📚 Concepts Covered

## 1️⃣ Bag of Words (BoW)

Bag of Words converts text into numerical vectors by counting the occurrence of each word in a document.

Example:

Document:

```
Machine Learning is amazing
```

Vocabulary:

```
Machine
Learning
is
amazing
```

Vector:

```
[1, 1, 1, 1]
```

BoW considers only the frequency of words and ignores grammar and word order.

---

## 2️⃣ TF-IDF (Term Frequency – Inverse Document Frequency)

TF-IDF improves upon Bag of Words by assigning importance to words.

- Frequently occurring words receive lower importance.
- Rare but meaningful words receive higher importance.

This helps distinguish documents more effectively.

---

## 3️⃣ Cosine Similarity

Cosine Similarity measures how similar two text vectors are.

Similarity Score Range:

- **1.0** → Exactly the same
- **0.0** → Completely different

Higher values indicate more similar documents.

---

# 📂 Project Workflow

```
Text Documents
       │
       ▼
Bag of Words
       │
       ▼
TF-IDF Vectorization
       │
       ▼
User Query
       │
       ▼
Convert Query into TF-IDF Vector
       │
       ▼
Cosine Similarity
       │
       ▼
Find Highest Similarity Score
       │
       ▼
Display Most Similar Document
```

---

# ▶️ How to Run

1. Clone the repository

```bash
git clone <your-repository-url>
```

2. Navigate to the project folder

```bash
cd Document-Similarity-Search
```

3. Install the required libraries

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook

```bash
jupyter notebook
```

5. Run all cells.

6. Enter your search query.

Example:

```
Enter your query:

machine learning
```

The program will display the most similar document along with its similarity score.

---

# 📸 Sample Output

```
=====================================================

🔍 User Query:
machine learning

=====================================================

📄 Most Similar Document:

Machine Learning is a branch of Artificial Intelligence
that enables computers to learn from data...

📊 Similarity Score: 0.87
```

---

# 🎯 Learning Outcomes

After completing this project, you will understand:

- Text Vectorization
- Bag of Words
- TF-IDF
- Cosine Similarity
- Document Search
- Basic Information Retrieval
- Foundations of Search Engines
- Introduction to NLP

---

# 🚀 Future Improvements

- Search from CSV files
- Load documents from text files
- Display Top-3 similar documents
- Build a Streamlit Web App
- Add document upload support
- Use Sentence Transformers for semantic search
- Integrate FAISS or ChromaDB for vector search

---

# 📖 References

- Scikit-learn Documentation
- Python Documentation
- NLP Fundamentals

---

## 👨‍💻 Author

**Kunal Walunj**

Machine Learning & AI Enthusiast

Currently learning **Natural Language Processing (NLP)** as part of my Machine Learning journey.

---

⭐ If you found this project useful, consider giving the repository a **Star**!