# 📧 Detecting Spam Emails Using TensorFlow in Python

## 📘 Project Overview
Spam messages are unsolicited or unwanted emails sent in bulk to users. Detecting such messages automatically helps prevent unnecessary clutter in users’ inboxes.  
This project builds a **Spam Email Detection Model** that classifies emails as **Spam** or **Ham (Not Spam)** using **TensorFlow**, one of the most popular deep learning frameworks.  

By leveraging **Natural Language Processing (NLP)** and **Deep Learning**, the model learns patterns and linguistic features commonly found in spam messages.

---

## 🎯 Project Objective
The main goal of this project is to:
- Automatically detect and filter out spam emails.  
- Reduce manual effort in sorting legitimate and spam messages.  
- Build a robust model using deep learning techniques (LSTM).  
- Achieve high accuracy in classifying text-based data.

---

## 🧠 Project Motivation
Spam detection is one of the classic and most impactful NLP applications.  
With the increasing volume of daily emails, manual filtering is impossible.  
This project demonstrates how **deep learning** and **text preprocessing** can work together to build a reliable, automated spam classifier.

---

## 📂 Dataset
The dataset contains labeled email data with two categories:
- **ham** → Legitimate (non-spam) emails  
- **spam** → Unwanted or malicious emails  

**Dataset Columns:**
- `label` – Indicates whether the email is spam or ham  
- `text` – The actual email content  

Total samples: **5171 rows**

---

## ⚙️ Steps Involved

### 1. Import Required Libraries
Libraries such as `pandas`, `numpy`, `nltk`, `tensorflow`, and `matplotlib` are used for data preprocessing, visualization, and model training.

### 2. Load and Inspect the Dataset
Load the dataset and explore its shape and label distribution using visualizations.

### 3. Handle Class Imbalance
Downsample the majority class (**Ham**) to match the minority class (**Spam**) for balanced training.

### 4. Text Preprocessing
Performed essential NLP cleaning steps:
- Removing punctuation and stopwords  
- Tokenizing the text  
- Converting text to lowercase  
- WordCloud visualization for frequent words  

### 5. Tokenization and Padding
Convert textual data into numeric form using `Tokenizer` and apply `pad_sequences` to ensure uniform input length.

### 6. Model Architecture (Sequential Model)
A deep learning model is built with the following layers:
- **Embedding Layer**: Converts words into dense vectors  
- **LSTM Layer**: Learns contextual patterns in text  
- **Dense Layers**: Extracts high-level features  
- **Sigmoid Output Layer**: Predicts Spam (1) or Ham (0)

### 7. Model Training
Model trained using:
- **Optimizer:** Adam  
- **Loss Function:** Binary Crossentropy  
- **Callbacks:** EarlyStopping and ReduceLROnPlateau  
- **Epochs:** 20  
- **Batch Size:** 32  

### 8. Model Evaluation
The model was evaluated on test data using accuracy as the performance metric.

---

## 📊 Results
| Metric | Value |
|--------|--------|
| **Test Loss** | 0.1202 |
| **Test Accuracy** | 97% |

✅ The model achieved a **97% accuracy**, proving highly effective in identifying spam emails.

---

## 📈 Training Visualization
Training and validation accuracy curves were plotted to observe performance over epochs, showing excellent learning stability without overfitting.

---

## 🧩 Technologies Used
- **Python**
- **TensorFlow / Keras**
- **NumPy & Pandas**
- **Matplotlib & Seaborn**
- **NLTK (Natural Language Toolkit)**
- **WordCloud**

---

   git clone https://github.com/yourusername/Spam-Email-Detection.git
