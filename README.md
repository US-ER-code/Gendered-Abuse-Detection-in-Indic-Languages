# Offensive Language Detection Across Indian Languages

A natural language processing (NLP) project that explores multiple models to identify offensive, hateful, and abusive content in Hinglish, Hindi, Tamil, and English social media text. The repository contains both the mid-term and final submissions, including experimentation notebooks, datasets, and presentation material.

## Project Structure

- **end_evaluation/**: Final submission artefacts
  - **codes/**: Jupyter notebooks covering Task 1–3 transfer learning experiments
  - **data/**: Final training and testing splits for HASOC 2020 & ULI datasets
  - **presentation.pptx**: Final presentation deck
  - **proposal.pdf**: Final proposal document
- **mid_evaluation/**: Mid-term submission artefacts
  - **submission/**: Mid-term deliverables
    - **cross_training/**: Supporting resources for cross-lingual experiments
    - **data/**: Mid-term training/testing splits
    - **logistic_regression.ipynb**: Baseline classical model experiments
    - **naive_bayes.ipynb**: Naive Bayes model notebook
    - **nb_and_svm.ipynb**: Combined Naive Bayes and SVM experiments
    - **proposal.pdf**: Mid-term proposal document
- **docs/** *(optional)*: Reserved for future generated documentation
- **group_information.pdf**: Team details
- **project_proposal.pdf**: Initial project proposal file

## Project Overview

The project evaluates multiple approaches for offensive language detection:

1. **Classical Machine Learning Baselines**: Logistic Regression, Naive Bayes, and SVM using TF-IDF features.
2. **Transfer Learning for Multilingual Tasks**: Transformer-based models fine-tuned for multi-class classification tasks across HASOC 2020 and ULI datasets.
3. **Cross-Lingual Evaluation**: Experiments comparing language-specific versus shared representations.

Results highlight the trade-offs between classical baselines and transformer-based models in terms of accuracy, generalization, and computation cost.

## Setup and Requirements

1. Create and activate a Python 3.10+ virtual environment.
2. Install the core dependencies:

   ```bash
   pip install -r requirements.txt
   ```

   If a `requirements.txt` file is not yet available, begin with:

   ```bash
   pip install transformers datasets torch scikit-learn pandas numpy
   ```

3. Ensure the dataset paths inside the notebooks point to the `data/` folders present in this repository.

## Usage

1. Open the relevant notebook (`.ipynb`) in Jupyter Lab or VS Code.
2. Update the data paths if running from a different environment.
3. Execute the notebook cells sequentially to reproduce the experiments.
4. For transformer-based notebooks, a GPU runtime (local or Colab) is strongly recommended.

## Contribution & Maintenance

- Keep the directory naming consistent and avoid re-introducing numeric prefixes when adding new artefacts.
- Place any new datasets under the appropriate `data/` folder with clear subdirectory names (`training/`, `testing/`).
- Document major experiments or model changes within the corresponding notebook or in `docs/` if created.
