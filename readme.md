# Next Word Prediction using LSTM and GRU

## Project Overview

This project implements a Next Word Prediction system using Deep Learning and Natural Language Processing techniques. The model is trained on Shakespeare's Hamlet dataset and predicts the most probable next word for a given input sequence.

## NLP Techniques Used

* Text Preprocessing
* Tokenization
* N-Gram Generation
* Word Indexing
* Trainable Word Embeddings

## Deep Learning Techniques Used

* LSTM (Long Short-Term Memory)
* GRU (Gated Recurrent Unit)
* Dropout Regularization
* Early Stopping

## Dataset

Shakespeare Hamlet text from the NLTK Gutenberg Corpus.

## Project Workflow

Text Data
→ Tokenization
→ N-Gram Sequence Generation
→ Padding
→ Embedding Layer
→ LSTM/GRU
→ Next Word Prediction

## Example

Input:

To be or not to be

Output:

that

(Actual output depends on training)

## Technologies Used

* Python
* TensorFlow / Keras
* NLTK
* NumPy
* Scikit-Learn

## Future Improvements

* Streamlit Web Application
* Transformer-Based Language Model
* Larger Shakespeare Corpus Training
