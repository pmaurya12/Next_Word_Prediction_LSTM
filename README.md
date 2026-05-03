# 🧠 Next Word Prediction Using LSTM

Predicts the next word in a sequence using an LSTM model trained on Shakespeare's *Hamlet*, deployed with Streamlit.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15.0-orange?logo=tensorflow&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red?logo=streamlit&logoColor=white)

---

## 🧱 Model Architecture

```
Embedding → LSTM(150) → Dropout(0.2) → LSTM(100) → Dense(softmax)
```

- **Loss:** Categorical Crossentropy  
- **Optimizer:** Adam  
- **Early Stopping:** Monitors `val_loss`

---

## 🚀 Run the App

```bash
pip install -r requirements.txt
streamlit run app.py
```

Make sure `next_word_lstm.h5` and `tokenizer.pickle` are in the same directory.

---

## 🖥️ Demo

Enter a sequence of words in the app and click **Predict Next Word**.

| Input                    | Predicted |
|--------------------------|-----------|
| `To be or not to`        | `be`      |
| `The lady doth protest`  | `too`     |

---

## 📦 Requirements

```
tensorflow==2.15.0
numpy
pandas
scikit-learn
streamlit
scikeras
```
