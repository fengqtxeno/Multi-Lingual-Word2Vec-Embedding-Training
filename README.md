# Multi-Lingual (EN/FR/CN) Word2Vec Embedding Training

## Project Overview

This project consists of three separate Jupyter Notebook scripts, each dedicated to training a **Word2Vec (Skip-gram)** word embedding model for a different language: English (EN), French (FR), and Chinese (CN).

The core of this project is to demonstrate a standardized workflow for generating static word embeddings from a raw text corpus. By strictly controlling the model hyperparameters across the different language scripts, this project allows for the comparison and validation of the embedding training process in different linguistic contexts, especially contrasting the processing of Chinese (which requires segmentation) with alphabetic languages.

The `swg` in the filenames indicates the algorithm used is **Skip-gram** (`sg=1`).

## Methodology: How Embeddings Were Trained

All three scripts follow a standardized workflow, which is only modified at the "Preprocessing" step to account for linguistic differences.

### 1\. Environment Setup and Data Loading

  * The scripts first mount Google Drive to access the raw text corpora stored in the cloud.
  * Each script loads its specific language corpus file (e.g., `corpus_en.txt`, `corpus_fr.txt`, `corpus_cn.txt`) from Google Drive.
  * The data is loaded and prepared for preprocessing.

### 2\. Language-Specific Preprocessing (Critical Step)

This is the only step that is adjusted based on the language, and it is essential for the success of the model training:

  * **English (`EN-swg-word2vec 1.07.ipynb`):**

      * Uses a standard process: text is converted to lowercase.
      * Punctuation is removed.
      * Tokenization is performed using `nltk` or `spaCy`.
      * English stopwords provided by `nltk` are removed.

  * **French (`Fr-swg-word2vec 1.08.ipynb`):**

      * Uses a standard process: text is converted to lowercase.
      * Punctuation is removed.
      * Tokenization is performed using `nltk` or `spaCy`'s French model.
      * French stopwords provided by `nltk` are removed.

  * **Chinese (`CN-swg-word2vec 1.07.ipynb`):**

      * **Chinese Segmentation:** Because Chinese sentences do not use spaces to separate words, the script uses the `jieba` segmentation library to tokenize sentences.
      * Punctuation (including Chinese punctuation) is removed.
      * Chinese stopwords (typically loaded from a custom stopword list) are removed.

The final preprocessed output for all scripts is a "list of sentences," where each sentence is itself a "list of tokens."

### 3\. Word2Vec Model Training

  * All three scripts use the `gensim.models.Word2Vec` library to train the model.
  * The preprocessed list of sentences is fed into the `Word2Vec` model.
  * **Model hyperparameters are strictly standardized** (see "Variable Control" below) to ensure a consistent training process.
  * All scripts use the **Skip-gram** algorithm (`sg=1`).

### 4\. Model Evaluation and Saving

  * After training, the scripts run qualitative similarity tests (e.g., `model.wv.most_similar()`) to assess model quality.
      * For example, testing "woman" + "king" - "man" in English, expecting "queen".
      * Similar semantic analogy tests are performed for French and Chinese.
  * The final trained model (a `gensim` object) is saved to Google Drive (e.g., `en_word2vec.model`) for use in downstream NLP tasks (like semantic search, text classification).

-----

## Experimental Variable Control

To ensure the models for all three languages were generated under comparable conditions, the following variables were strictly controlled:

1.  **Standardized Core Algorithm:**

      * All three scripts used `gensim.models.Word2Vec` as the sole training algorithm.

2.  **Standardized Hyperparameters:**

      * This is the **most critical control** in the project. Although the preprocessing *tools* differed, the `Word2Vec` model's **training hyperparameters** were kept identical across all scripts to ensure a fair training process:
          * `sg=1`: Explicitly uses the **Skip-gram** algorithm.
          * `vector_size` (Embedding Dimension): Fixed to the same dimension for all languages (e.g., 300).
          * `window` (Window Size): Fixed to the same size for all languages (e.g., 5).
          * `min_count` (Minimum Word Frequency): Fixed to the same threshold (e.g., 5 or 10) to filter out low-frequency noise.
          * `epochs` (Training Iterations): Ensured all models were trained for the same number of epochs.

3.  **Conceptually Identical Preprocessing:**

      * While different languages (especially Chinese vs. English) require different **tools** (`jieba` vs. `nltk`) for preprocessing, they all follow the **exact same conceptual steps**:
        1.  Tokenize sentences into words.
        2.  Remove punctuation.
        3.  Remove stopwords.
      * This control method ensures that the only variable is the "language and its corresponding tool," not the "preprocessing workflow" itself.

4.  **Isolated Data Sources:**

      * Each script uses only its corresponding language corpus, ensuring the purity of the training data.

-----

## How to Run the Project

1.  **Prerequisites:**

      * A Google Account with access to Google Colab and Google Drive.
      * Raw text corpora for the three languages (e.g., in `.txt` format).

2.  **Setup:**

      * Upload your corpus files to a specific location in your Google Drive (e.g., `/content/drive/My Drive/Corpora/`).
      * Open one of the `.ipynb` scripts in Google Colab.
      * **Important:** Modify the file path variables in the script to point to your uploaded corpus files.

3.  **Install Dependencies:**

      * Run the first code cell to install all necessary Python packages:
        ```bash
        !pip install gensim nltk spacy jieba
        ```
      * The scripts may also require downloading specific `nltk` resources (like stopword lists).

4.  **Execution:**

      * In Colab, run all cells (e.g., "Runtime" \> "Run all").
      * The script will:
        1.  Prompt you to mount your Google Drive.
        2.  Load and preprocess your corpus file (Chinese segmentation may take several minutes).
        3.  Train the Word2Vec model (this can be time-consuming, depending on corpus size).
        4.  Print the results of the word similarity tests to the console.
        5.  Save the final trained `.model` file to your specified Google Drive path.