# CV INSIGHTS: Resume Categorizer and Ranker

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-0.24%2B-orange.svg)
![Flask](https://img.shields.io/badge/Web%20Framework-Flask-lightgrey.svg)
![Accuracy](https://img.shields.io/badge/Accuracy-~98%25-brightgreen.svg)

CV INSIGHTS is an intelligent system designed to streamline the recruitment process by accurately categorizing resumes into predefined job roles and ranking candidates based on the model's confidence in its classification. This system boasts approximately 98% accuracy on test data, making it a reliable tool for initial resume screening.

## 🌟 Features

* **Intelligent Categorization**: Utilizes a `OneVsRestClassifier` to precisely classify resumes into relevant job categories, enabling efficient filtering of applications.
* **Confidence-Based Ranking**: Ranks candidates by leveraging the classification confidence scores, allowing recruiters to quickly identify and prioritize the most suitable applicants based on the model's certainty.
* **Modular Pipeline**: Implements a robust and scalable machine learning pipeline consisting of the following sequential stages:
    * **Preprocessing**: Cleans and prepares raw resume text data, handling noise and transforming it into a structured format.
    * **Feature Extraction**: Converts processed text data into numerical features (e.g., TF-IDF, Word Embeddings) suitable for machine learning models.
    * **Classification**: Assigns resumes to appropriate job categories using the trained model.
    * **Ranking**: Orders classified resumes based on the confidence scores from the classification step.
* **Web Interface Support**: Includes dedicated directories (`templates/`, `static/`, `temp/`) indicating support for a user-friendly web interface, allowing for easy resume uploads and interactive results.

## 🛠️ Technologies Used

The project is built primarily with Python and leverages powerful libraries for data science, machine learning, and web development:

* **Python 3.x**: The core programming language.
* **`scikit-learn`**: Essential for machine learning algorithms, model training, and the `OneVsRestClassifier`.
* **`pandas`**: Used for efficient data manipulation and analysis.
* **`numpy`**: Provides fundamental numerical operations.
* **`nltk` / `spacy`**: Likely used for Natural Language Processing (NLP) tasks such as tokenization, stemming/lemmatization, and stop-word removal during preprocessing.
* **`Flask`**: (Inferred) A lightweight web framework used to build the web interface.
* **`pickle`**: For serializing and deserializing the pre-trained machine learning pipeline (`resume_pipeline.pkl`).

### Project Components:

* `main.py`: The primary script for running the application, likely handling both model predictions and serving the web interface.
* `resume_screening_With_Pipeline.ipynb`: A comprehensive Jupyter notebook providing a full development walkthrough, from data loading to model training and evaluation. An invaluable resource for understanding the project's mechanics.
* `resume_pipeline.pkl`: The serialized (pre-trained) machine learning pipeline, ready for immediate use in predictions.
* `templates/`: Directory for HTML template files used by the web interface.
* `static/`: Directory for static assets like CSS stylesheets, JavaScript files, and images for the web interface.
* `temp/`: A temporary directory, potentially used for storing uploaded files or intermediate processing outputs.

## 🚀 Getting Started

Follow these instructions to set up and run the CV INSIGHTS project on your local machine.

### Prerequisites

Ensure you have Python 3.6 or higher installed on your system. It is highly recommended to use a virtual environment to manage dependencies.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/PrathamMahajan/Resume-Categorizer-and-Ranker.git](https://github.com/PrathamMahajan/Resume-Categorizer-and-Ranker.git)
    ```
2.  **Navigate into the project directory:**
    ```bash
    cd Resume-Categorizer-and-Ranker
    ```
3.  **Create and activate a virtual environment (recommended):**
    ```bash
    python -m venv venv
    # On Windows:
    # .\venv\Scripts\activate
    # On macOS/Linux:
    # source venv/bin/activate
    ```
4.  **Install dependencies:**
    While a `requirements.txt` file was not directly available, you can install the likely necessary libraries using pip.
    ```bash
    pip install scikit-learn pandas numpy nltk Flask
    # If using spaCy for NLP, you might also need to download a language model:
    # pip install spacy
    # python -m spacy download en_core_web_sm
    ```

### Usage

The project can be interacted with either by running the `main.py` script directly for predictions or by launching its web interface.

#### 1. Running Predictions via `main.py`

To use the pre-trained model for direct resume categorization and ranking:

```bash
python main.py
