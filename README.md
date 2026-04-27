# 🧠 AI & Data Science Projects Portfolio

This repository contains multiple AI/ML projects focused on real-world applications including conversational AI, mental health support systems, and stock price prediction.

---

## 📌 Task 1: General Health Query Chatbot (Prompt Engineering)

### 🎯 Objective
Build a chatbot that answers general health-related questions using a Large Language Model (LLM) with safe and user-friendly responses.

### 📊 Dataset Used
No custom dataset. The model relies on:
- Pretrained LLM knowledge (Gemini API)

### 🤖 Model Applied
- Gemini (Google Generative AI API)
- Prompt Engineering techniques

### 🔑 Key Results & Findings
- Successfully generated clear, concise health responses
- Implemented safety filtering to avoid harmful medical advice
- Learned importance of prompt design in controlling tone and behavior

---

## 📌 Task 2: Stock Price Prediction (Short-Term)

### 🎯 Objective
Predict the next day's closing stock price using historical stock data.

### 📊 Dataset Used
- Stock data fetched using `yfinance`
- Features:
  - Open
  - High
  - Low
  - Volume
- Target:
  - Next day Close price

### 🤖 Models Applied
- Linear Regression
- Random Forest Regressor

### 🔑 Key Results & Findings
- Random Forest outperformed Linear Regression due to its ability to model non-linear relationships
- Time-series handling (no shuffling) was critical for realistic predictions
- Model predictions followed general trends but lacked precision due to market volatility

---

## 📌 Task 3: (Optional / Add if you have one)
*(You can add another task here if needed)*

---

## 📌 Task 4: Mental Health Support Chatbot (Fine-Tuned LLM)

### 🎯 Objective
Build an empathetic chatbot capable of responding to emotional and mental health-related queries.

### 📊 Dataset Used
- EmpatheticDialogues (Facebook AI)
  - Multi-turn conversational dataset
  - Converted into user-response pairs

### 🤖 Models Applied
- DistilGPT2 (Base Model)
- LoRA (Low-Rank Adaptation) for efficient fine-tuning
- Hugging Face Transformers Trainer API

### 🔑 Key Results & Findings
- Successfully fine-tuned a small LLM for empathetic responses
- Learned dataset transformation (multi-turn → supervised pairs)
- Observed that small models tend to:
  - Repeat responses
  - Lose context
- Improved outputs using:
  - Prompt engineering
  - Decoding controls (temperature, top-p, repetition penalty)
- Demonstrated importance of:
  - Data quality
  - Model size
  - Proper tokenization and label masking

---

## 🛠️ Skills Demonstrated

- Prompt Engineering
- LLM API Integration (Gemini)
- Fine-Tuning LLMs (LoRA, Hugging Face)
- Dataset Preprocessing & Transformation
- Time Series Analysis
- Regression Modeling
- Model Evaluation & Visualization
- Conversational AI Design
- Safety Handling in AI Systems

---

## 🚀 Future Improvements

- Upgrade chatbot to larger models (e.g., Mistral-7B with QLoRA)
- Add Streamlit-based UI for deployment
- Improve emotional intelligence using sentiment detection
- Enhance stock prediction using LSTM/Deep Learning models

---

## 📎 Conclusion

This repository demonstrates practical implementation of AI systems across:
- Conversational AI
- Mental health applications
- Financial prediction

It highlights both the **capabilities and limitations** of machine learning models in real-world scenarios.

---
