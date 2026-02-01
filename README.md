# ToxicityDetectionDL

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13%2B-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

A deep learning project for detecting toxic comments in text using LSTM neural networks and TensorFlow/Keras.

## 📋 Project Overview

This project implements a multi-label text classification model to identify toxic comments across multiple categories:
- Toxic
- Severe Toxic
- Obscene
- Threat
- Insult
- Identity Hate

The model uses Natural Language Processing (NLP) techniques and deep learning to analyze text and predict toxicity levels.

## 🚀 Features

- **Text Vectorization**: Converts text data into numerical format for model training
- **LSTM Neural Network**: Deep learning architecture for sequential text analysis
- **Multi-label Classification**: Predicts multiple toxicity categories simultaneously
- **Model Evaluation**: Comprehensive metrics including precision, recall, and accuracy
- **Interactive Interface**: Gradio web UI for testing predictions

## 🛠️ Technologies Used

- **TensorFlow/Keras**: Deep learning framework
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning utilities
- **NLTK**: Natural language processing
- **Gradio**: Interactive web interface
- **Matplotlib**: Data visualization

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/Thotaiah16/ToxicityDetectionDL.git
cd ToxicityDetectionDL
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

## 📊 Dataset

This project requires the Toxic Comment Classification dataset. 

**Expected file**: `train (1).csv`

You can download the dataset from:
- [Kaggle Toxic Comment Classification Challenge](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge/data)

Place the CSV file in the project root directory.

## 🎯 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook "DeepLearning (2).ipynb"
```

2. Run all cells sequentially:
   - Install dependencies
   - Load and preprocess data
   - Train the model
   - Evaluate performance
   - Launch interactive Gradio interface

3. Use the Gradio interface to test predictions on custom text inputs

## 📈 Model Architecture

- **Text Vectorization Layer**: Converts text to sequences (max 200,000 tokens)
- **Embedding Layer**: Creates word embeddings
- **Bidirectional LSTM**: Captures sequential patterns in both directions
- **Dense Layers**: Learns complex feature representations
- **Output Layer**: Multi-label sigmoid activation for 6 toxicity categories

## 📊 Results

The model is evaluated on:
- Precision
- Recall
- Accuracy
- Per-category performance metrics

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Thotaiah** - [GitHub Profile](https://github.com/Thotaiah16)

## 🙏 Acknowledgments

- Kaggle for providing the Toxic Comment Classification dataset
- TensorFlow team for the excellent deep learning framework
