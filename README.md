# Email Spam Detection

An NLP and machine learning based email spam detection system that classifies emails as Spam or Ham (Not Spam).

The project includes email text preprocessing, feature extraction, machine learning model training, evaluation, prediction, and a FastAPI-based API for serving predictions.

## Features

- Email text preprocessing
- Natural Language Processing (NLP)
- Text feature extraction using Count Vectorization
- Machine learning based spam classification
- Model training and evaluation
- Email prediction
- FastAPI REST API
- Spam email quarantine mechanism
- Trained model persistence using Pickle

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- Count Vectorizer
- FastAPI
- Uvicorn
- Pickle
- Jupyter Notebook

## Project Structure

    email_spam_detection/
    ├── data/
    │   └── Dataset and application data
    ├── models/
    │   ├── count_vectorizer.pkl
    │   └── spam_model.pkl
    ├── notebooks/
    │   └── Exploratory analysis and experiments
    ├── src/
    │   ├── api/
    │   │   └── app.py
    │   ├── data/
    │   │   ├── load_data.py
    │   │   ├── preprocess.py
    │   │   └── process_dataset.py
    │   ├── features/
    │   │   └── vectorizer.py
    │   ├── models/
    │   │   ├── build_model.py
    │   │   ├── evaluate.py
    │   │   ├── optimize.py
    │   │   ├── predict.py
    │   │   └── train.py
    │   ├── quarantine/
    │   │   └── store.py
    │   └── utils/
    ├── .gitignore
    ├── main.py
    ├── requirements.txt
    └── README.md

## Machine Learning Workflow

    Email Input
         ↓
    Text Preprocessing
         ↓
    Feature Extraction
         ↓
    Count Vectorization
         ↓
    Machine Learning Model
         ↓
    Prediction
         ↓
    Spam / Ham
         ↓
    Quarantine if Spam

## Installation

### 1. Clone the Repository

    git clone https://github.com/YOUR-USERNAME/email-spam-detection.git
    cd email-spam-detection

### 2. Create a Virtual Environment

On Windows:

    python -m venv .venv

### 3. Activate the Virtual Environment

For Windows PowerShell:

    .\.venv\Scripts\Activate.ps1

### 4. Install Dependencies

    pip install -r requirements.txt

## Running the Application

### Run Prediction

    python -m src.models.predict

### Start the FastAPI Server

    python -m uvicorn src.api.app:app --reload

The API will be available at:

    http://127.0.0.1:8000

FastAPI interactive documentation:

    http://127.0.0.1:8000/docs

## Model Files

The trained models are included in the models/ directory:

- spam_model.pkl - trained spam classification model
- count_vectorizer.pkl - trained text vectorizer

These files allow predictions to be performed without retraining the model.

## Dataset

The required dataset is included in the data/ directory.

The dataset is used for training and evaluating the email spam classification model.

## Project Workflow

The overall system follows these steps:

1. Load the email dataset.
2. Preprocess the email text.
3. Convert text into numerical features using Count Vectorization.
4. Train the machine learning classification model.
5. Evaluate the model performance.
6. Save the trained model and vectorizer.
7. Use the trained model to classify new emails.
8. Quarantine emails identified as spam.

## Future Enhancements

- Integration with an email service
- Improved NLP preprocessing
- Comparison of multiple machine learning algorithms
- Real-time email classification
- Docker-based deployment
- Cloud deployment of the FastAPI application
- Web-based user interface

## Author

**Sasikala Nagarajan**

