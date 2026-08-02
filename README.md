# Phishing URL Detection using Machine Learning

## Overview

This project aims to detect phishing websites using machine learning techniques based on URL-derived features. Phishing attacks are a major cybersecurity threat, and identifying malicious URLs can help protect users from credential theft and fraudulent websites.

## Objective

To build and compare multiple machine learning models for classifying URLs as **phishing** or **legitimate**.

## Features Used

The dataset includes URL-based characteristics such as:

- URL length
- Presence of special characters
- Number of subdomains
- HTTPS usage
- Prefix/suffix patterns
- Other lexical and structural URL features

## Technologies Used

- **Python**
- **Pandas**
- **NumPy**
- **Scikit-learn**
- **Matplotlib**
- **Seaborn**
- **XGBoost**
- **LightGBM**
- **Google Colab**

## Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- AdaBoost
- XGBoost
- LightGBM

## Workflow

1. Load and inspect the dataset
2. Preprocess the data
3. Split into training and testing sets
4. Train multiple classification models
5. Evaluate using accuracy and other metrics
6. Compare model performance

## Results

The project compares the performance of several classifiers to identify the most effective model for phishing URL detection.

### Model Accuracy Comparison

![Accuracy Comparison](Images/ComparisonOfClassifiers.png)


## Repository Structure

```text
phishing-url-detection-ml/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebook/
│   └── phishing_url_detection.ipynb
│
└── images/
```

## How to Run

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/phishing-url-detection-ml.git
cd phishing-url-detection-ml
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Open the notebook

Run the notebook using **Jupyter Notebook** or **Google Colab**.

## Future Improvements

- Hyperparameter tuning
- Feature selection
- Deep learning approaches
- Real-time URL prediction API
- Browser extension integration

## Author

**Sadia Khanam**

- GitHub: https://github.com/Sadia211
- LinkedIn: https://linkedin.com/in/sadia-khanam-9a02222b8
