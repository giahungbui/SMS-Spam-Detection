# 📩 SMS Spam Detection with Bidirectional LSTM and Attention

## Project Overview
This project implements a deep learning model for **SMS spam classification** using a **Bidirectional Long Short-Term Memory (BiLSTM)** network combined with an **Attention mechanism**. The goal is to automatically detect spam messages by learning contextual relationships and identifying important keywords within SMS text data.

Spam messages often contain phishing links, scams, or unwanted promotional content. Traditional rule-based filters struggle to adapt to the constantly evolving language used in spam messages. To address this challenge, this project applies deep learning techniques that can capture sequential dependencies in text and focus on the most informative words when making predictions.

The model is trained and evaluated using the **SMS Spam Collection Dataset**, which contains over **5,500 labeled SMS messages** classified as either **ham (legitimate)** or **spam**.

---

## ⚙️ Model Approach
The spam detection system is built using the following deep learning components:

- **Embedding Layer** – converts words into dense vector representations that capture semantic relationships.
- **Bidirectional LSTM (BiLSTM)** – processes text sequences in both forward and backward directions to capture contextual meaning.
- **Attention Mechanism** – allows the model to focus on important words that strongly indicate spam messages.
- **Fully Connected Layers** – transform extracted features into a final binary spam prediction.

Text preprocessing techniques such as tokenization, stopword removal, lemmatization, and sequence padding are applied to prepare the data for training.

---

## 📊 Model Performance
The final model achieved strong classification performance on the test dataset, with approximately **97% accuracy** and high precision and recall for spam detection. The results demonstrate that combining **BiLSTM with an attention mechanism** can effectively capture contextual patterns in SMS messages and identify spam with high reliability.

---

## 📄 Full Project Documentation
The complete project report, including:

- Dataset description and analysis  
- Data preprocessing pipeline  
- Model architecture and implementation  
- Training process and evaluation results  
- Confusion matrix and performance metrics  

is available in this repository.


---

## 🧠 Key Focus Areas
- Natural Language Processing (NLP)
- Deep Learning for Text Classification
- Bidirectional LSTM Networks
- Attention Mechanisms in Neural Networks
- Spam Detection and Message Filtering
