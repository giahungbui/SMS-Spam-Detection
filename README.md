# SMS Spam Detection Using Bidirectional LSTM and Attention

This project implements a deep learning model for detecting spam messages in SMS text data. The system uses a **Bidirectional Long Short-Term Memory (BiLSTM)** network combined with an **Attention mechanism** to classify messages as either **spam** or **ham (legitimate)**.

Spam messages are a common issue in digital communication, often containing phishing links, scams, or unwanted advertisements. Traditional rule-based filtering methods struggle to adapt to the constantly changing language used in spam messages. To address this problem, this project applies deep learning techniques that can learn contextual patterns and word dependencies directly from text data.

The model is trained on the **SMS Spam Collection Dataset**, which contains 5,572 labeled SMS messages. Text preprocessing, tokenization, and sequence padding are applied before training the neural network. The BiLSTM layers capture contextual information from both forward and backward directions of the message, while the Attention mechanism helps the model focus on the most important words that indicate spam.

The final model achieves high classification performance, demonstrating the effectiveness of combining sequential deep learning models with attention mechanisms for text classification tasks.

For full implementation details, methodology, experiments, and evaluation results, please refer to the full report included in this repository.
