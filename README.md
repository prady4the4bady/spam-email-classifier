# Spam Message Classifier

This project implements an advanced spam message classifier using Natural Language Processing (NLP) and Machine Learning (ML) techniques. It uses the SMS Spam Collection Dataset to train multiple models with advanced preprocessing, feature engineering, and evaluation.

## Features

- Downloads and loads the SMS Spam Collection Dataset
- Advanced preprocessing: cleaning, tokenization, stop word removal, lemmatization
- Feature extraction: TF-IDF with n-grams (unigrams and bigrams)
- Model comparison: Naive Bayes, SVM, Random Forest with cross-validation
- Hyperparameter tuning using Grid Search
- Evaluation with accuracy, precision, recall, F1-score, confusion matrix
- Visualizations: Confusion matrix and ROC curve
- Predictions on new messages

## Requirements

- Python 3.7+
- Libraries listed in requirements.txt

## Installation

1. Clone or download the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Download NLTK data (done in the notebook)

## Usage

Run the Jupyter notebook `spam_classifier.ipynb` to train models, compare them, tune hyperparameters, and make predictions.

The notebook includes:
- Basic model training and evaluation
- Advanced preprocessing with lemmatization
- Feature extraction with n-grams
- Model comparison (Naive Bayes, SVM, Random Forest)
- Hyperparameter tuning
- Visualizations
- Comprehensive testing with 20+ complex examples
- Sorting messages by spam confidence scores

## Results

- SVM with linear kernel achieves ~98.7% accuracy after tuning
- Data augmentation improves performance to ~98.8%
- Includes cross-validation and detailed metrics
- Visual plots for model evaluation
- Comprehensive test set with 95%+ accuracy on diverse examples
- Edge case testing with 20+ challenging scenarios
- Spam confidence scoring for prioritization

## Model Improvements

- **Data Augmentation**: Synthetic examples generated from training data
- **Edge Case Testing**: Covers short messages, all caps, numbers, ambiguous content
- **Confidence Scoring**: Decision function for ranking message spamminess
- **Error Analysis**: Identifies model weaknesses for future improvements

## Security Note

This is an educational implementation. In production, ensure proper input validation and consider more advanced models.

## License

Open source, using only open-source tools.