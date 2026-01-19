## Project Overview
This project focuses on classifying doctor–patient conversations into predefined clinical intent categories using Natural Language Processing (NLP). The goal is to evaluate and compare traditional machine learning, deep learning, and transformer-based models to determine the most effective approach for healthcare text classification.

The dataset consists of conversational text labeled into 15 intent classes such as DIAGNOSE, REQUEST_INFORMATION, THANK, and others.

---

## Problem Statement
Healthcare conversations are complex and context-driven. Automatically identifying the intent behind each utterance can help improve clinical documentation, patient engagement analysis, and AI-assisted healthcare systems.

---

## Methodology
- Text preprocessing and cleaning
- Tokenization and vectorization
- Model development and comparison:
  - Support Vector Machine (SVM)
  - Random Forest
  - Convolutional Neural Network (CNN)
  - Long Short-Term Memory (LSTM)
  - Transformer model: DeBERTa-v3-large
- Model evaluation using Accuracy and Macro F1 Score

---

## Results
- Transformer-based models significantly outperformed traditional and deep learning approaches
- **DeBERTa-v3-large achieved:**
  - Accuracy: 83.57%
  - Macro F1 Score: 85%

---

## Tools & Technologies
- Python
- Scikit-learn
- TensorFlow / PyTorch
- Hugging Face Transformers
- Pandas, NumPy
- NLP preprocessing techniques

---

## Key Takeaways
- Transformer models capture contextual meaning better than traditional approaches
- Macro F1-score is critical when dealing with multi-class and imbalanced datasets
- NLP has strong potential in improving healthcare communication systems

---

## Skills Demonstrated
- Natural Language Processing (NLP)
- Text Classification
- Deep Learning (CNN, LSTM)
- Transformer Models (DeBERTa)
- Model Evaluation & Performance Metrics
- Healthcare Data Analytics

---

## Author
**Chandhini Kerachan Muraleedharan**  
Master of Decision Analytics – Data Science  
Virginia Commonwealth University
