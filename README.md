# SMS Spam Classification using NLP

A Python-based Natural Language Processing project that classifies SMS messages as spam or ham. This project compares a statistical machine learning model using TF-IDF with Logistic Regression and an embedding-based deep learning model using DistilBERT.

## Project Overview

This project focuses on SMS spam detection using text classification techniques. The objective is to preprocess text data, train classification models, evaluate model performance, and compare the strengths and limitations of traditional and modern NLP approaches.

The project was completed in a Jupyter Notebook environment and uses the SMS Spam Collection dataset.

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- Scikit-learn
- TensorFlow
- Transformers
- DistilBERT
- Natural Language Processing

## Key Features

- Load and explore SMS text data
- Clean and prepare labelled text messages
- Convert text into numerical features using TF-IDF
- Train a Logistic Regression classification model
- Train and evaluate a DistilBERT-based classification model
- Compare model performance using accuracy, precision, recall, and F1 score
- Present findings in a clear notebook format

## Project Structure

```text
sms-spam-classification-nlp/
├── CM 3060 NLP.ipynb
├── spam.csv
└── README.md
```

## Dataset

The dataset contains SMS messages labelled as:

- `ham` - normal message
- `spam` - spam message

The model uses the text message content to predict whether a message is spam or not.

## Main Workflow

1. **Data Loading**  
   Imported the SMS dataset using Pandas.

2. **Data Preprocessing**  
   Cleaned the dataset and converted labels into numerical values.

3. **TF-IDF Feature Extraction**  
   Converted SMS text into numerical features using TF-IDF.

4. **Logistic Regression Model**  
   Trained a baseline statistical model for spam classification.

5. **DistilBERT Model**  
   Used a transformer-based model to compare performance against the baseline model.

6. **Model Evaluation**  
   Evaluated model performance using accuracy, precision, recall, and F1 score.

7. **Result Comparison**  
   Compared the efficiency and performance of traditional machine learning and transformer-based approaches.

## How to Run

1. Clone or download this repository.

2. Install the required Python libraries:

```bash
pip install pandas scikit-learn tensorflow transformers jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the notebook:

```text
CM 3060 NLP.ipynb
```

5. Run the notebook cells step by step.

## What I Learned

Through this project, I practised:

- Text preprocessing for NLP tasks
- Using TF-IDF for feature extraction
- Building a Logistic Regression text classification model
- Using DistilBERT for text classification
- Evaluating model performance with classification metrics
- Comparing traditional machine learning and transformer-based NLP methods
- Presenting model results clearly in a Jupyter Notebook

## Possible Improvements

- Improve preprocessing techniques
- Try additional machine learning models
- Tune model hyperparameters
- Use more transformer-based models
- Add visual charts for model comparison
- Deploy the model as a simple web application

## Note

This project was developed as part of my academic coursework and portfolio.
