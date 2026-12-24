<p align="center">
  <img src="assets/logo.png" alt="Spam or Ham logo" width="128" height="128">
</p>

# Spam or Ham? Bayesian Email Classifier

A **from-scratch Multinomial Naive Bayes** email spam filter with Laplace smoothing and log-probabilities, benchmarked against `scikit-learn` (`TfidfVectorizer` + `MultinomialNB`).

Originally developed at **Indian Statistical Institute, Chennai** (PGD in Statistical Methods & Analytics) by **Adarsh Kumar** and **Sourav Ghosh**, supervised by **Dr. Sampangi Raman**.

## Open in Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adarshkumar6341/spam-or-ham/blob/main/Spam%20filtering%20Project.ipynb)

## Key Upgrades & Bug Fixes

- **Removed duplicate file:** Deleted the extension-less duplicate `Spam filtering Project` copy of the notebook.
- **Fixed class prior math:** Class priors `P(ham)` / `P(spam)` now use **document counts**, not total word counts.
- **Fixed data leakage:** Split-size sensitivity experiment now trains a **fresh classifier** per split instead of accumulating word counts across iterations.
- **Fixed indexing & CSV loading:** Safely resolves columns and removes off-by-one `random.randint` indexing.
- **Added full metrics & baseline:** Precision, recall, F1, confusion matrix, and side-by-side comparison with `scikit-learn`.
- **Zero-setup dataset download:** Switched to `kagglehub`.

## Dataset

[Spam Mails Dataset on Kaggle](https://www.kaggle.com/datasets/venky73/spam-mails-dataset)
