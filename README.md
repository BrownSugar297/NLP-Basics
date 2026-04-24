# Natural Language Processing (NLP) Fundamentals:

This repository contains a collection of Jupyter Notebooks demonstrating essential techniques in Natural Language Processing (NLP). From basic text cleaning to advanced vectorization and sentiment analysis, these notebooks serve as a practical guide to handling and analyzing textual data using Python.

## 📂 Project Structure & Key Concepts

### 1. [Tokenization and Stemming](./Tokenization%20and%20Stemming.ipynb)
* **Tokenization**: Breaking down sentences into individual words or units.
* **Stemming**: Reducing words to their root or base form (e.g., "processing" to "process") using the `PorterStemmer`.

### 2. [Regular Expressions (Regex)](./Regular_Expressions.ipynb)
* Using Python's `re` module to find, match, and clean specific patterns.
* Automating text cleaning tasks like removing special characters or formatting.

### 3. [Part-of-Speech (POS) Tagging](./Part-of-speech%20Tagging.ipynb)
* Labeling words in a sentence as nouns, verbs, adjectives, etc., using `nltk.pos_tag`.

### 4. [Bag of Words (BOW)](./Bag%20of%20Word%20(BOW).ipynb)
* Creating a numerical representation of text based on word frequency using Scikit-Learn's `CountVectorizer`.

### 5. [TF-IDF Vectorization](./TF-IDF%20vectorization.ipynb)
* Using **Term Frequency-Inverse Document Frequency** to evaluate word importance while de-emphasizing common stop words.

### 6. [Sentiment Analysis](./Sentimenet%20Analysis.ipynb)
* Utilizing the **VADER** tool to calculate polarity scores and determine if the text is Positive, Negative, or Neutral.

---

## 🛠️ Installation & Requirements

To run these notebooks, you will need Python installed along with the following libraries:

```bash
pip install nltk pandas scikit-learn
You will also need to download the necessary NLTK data packages within your Python environment:

Python
import nltk
nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
nltk.download('vader_lexicon')
🚀 Usage
Clone the repository:

Bash
git clone <your-repository-url>
Navigate to the directory:

Bash
cd <your-repository-folder-name>
Launch Jupyter:

Bash
jupyter notebook
Explore: Open any .ipynb file to see the code, logic, and results.

Developed as a comprehensive guide to NLP basics.
