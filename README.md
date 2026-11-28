# UniLex NLP Project

NLP course project, Imam Abdulrahman Bin Faisal University
Section 9FA2, Group 1. Instructor: Dr. Hayat Alfaghum

## About
UniLex is our student-friendly dictionary for AI and CS terms. For this course we test one part of it: when a student asks a question in their own words, can the system tell which concept they mean?

We compare two methods on 16 concepts:
- Method 1: TF-IDF + Logistic Regression
- Method 2: Sentence-BERT (all-MiniLM-L6-v2) + Logistic Regression

Our question: which method finds the right concept more reliably?

The 16 concepts are Overfitting, Underfitting, Regularization, Dropout, Cross-validation, Gradient Descent, Learning Rate, Backpropagation, Tokenization, Stop Word, Stemming, Lemmatization, TF-IDF, Hallucination, Transfer Learning and Confusion Matrix.

## Results
Both methods were tested on the same 48 questions.

| Method | Correct | Accuracy | Macro F1 |
|---|---|---|---|
| TF-IDF + LR | 44/48 | 0.9167 | 0.9155 |
| SBERT + LR | 47/48 | 0.9792 | 0.9786 |

SBERT did better (1 mistake vs 4). But the test set is small (3 questions per concept), so the gap is only 3 questions and we can't say it is clearly better. Full results, confusion matrices and error analysis are in the notebook and the report.

## Files
- `UniLex_Comparison_CSV.ipynb` : the notebook
- `UniLex_Questions.csv` : the 320 questions
- `member_examples.csv` : 2 questions written by each member (tested separately)
- `requirements.txt` : packages we used
- `DATA_CARD.md` : where the data comes from
- `report/` : the final report (PDF)

## How to run
In Google Colab:
1. Open the notebook: [Open in Colab](https://colab.research.google.com/github/lamiaans/UniLexNLP/blob/main/UniLex_Comparison_CSV.ipynb)
2. Click Runtime, then "Run all". The notebook downloads the two csv files from this repo by itself, so nothing needs to be uploaded. It takes around 2 minutes.

On your own computer:
```
      pip install -r requirements.txt
      jupyter notebook UniLex_Comparison_CSV.ipynb
```
Keep the two csv files in the same folder as the notebook.

## Try it
The "Try it" section has a function `try_it("your question")`. It shows what both models predict, without training again. If you give it an empty text it tells you to enter a question.

## Data
- 80 questions are real titles from Stack Exchange (Data Science, Cross Validated, Stack Overflow, AI). Links and authors are in the csv.
- 240 questions were written with Claude's help and checked by our team.

Split: train 223, dev 48, test 48, plus 1 near-duplicate question that we left out of training. The test set only uses the real Stack Exchange questions (3 per concept). The dev set is all AI-assisted questions. Train, dev and test do not share any questions. We picked the settings (C) on the dev set only, seed = 42.

## Credits
- Stack Exchange questions (CC BY-SA)
- Sentence-BERT paper: Reimers and Gurevych, 2019
- BERT paper: Devlin et al., 2019
- scikit-learn and the sentence-transformers library
- Claude (Anthropic) helped write the AI-assisted questions

## Team
Sara Mousa Almousa (leader), Tala Abdullah Alghamdi, Lamya Khalid Alansari, Samar Ali Alyami
