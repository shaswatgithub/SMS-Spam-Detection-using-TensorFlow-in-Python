📩 SMS Spam Detection using TensorFlow 🧠

Detecting spam messages using Deep Learning! Let's classify text messages as ham (legit) or spam (junk) using various models from traditional ML to deep learning and transfer learning 🚀.

🧪 Tech Stack & Libraries Used
👩‍💻 Programming Language:

Python 🐍

📚 Libraries & Frameworks:

NumPy (numpy) 🔢

Pandas (pandas) 🐼

Matplotlib & Seaborn (matplotlib, seaborn) 📊

Scikit-learn (sklearn) 🤖

TensorFlow & Keras (tensorflow, keras) 🧠

TensorFlow Hub (tensorflow_hub) 🔌


📝 Project Summary
🔍 EDA (Exploratory Data Analysis)

Cleaned the dataset 🧹

Converted labels (ham → 0, spam → 1) 🔢

Visualized label distribution 📊

Found avg sentence length & unique word count 🧮🔡

✂️ Preprocessing

Split the data into training and test sets (80/20) 📚

🏗️ Models Built
🧪 Baseline: Naive Bayes (TF-IDF)

Used TfidfVectorizer + MultinomialNB ✍️

Basic model for comparison 📊

🤖 Model 1: Embedding + DNN

TextVectorization + custom Embedding

Simple dense neural network 💡

🔁 Model 2: BiLSTM

Used Bidirectional LSTM layers ⏪⏩

Better context capture for sequences 🧠

🌐 Model 3: Transfer Learning (USE)

Used Universal Sentence Encoder from TensorFlow Hub 🔌

Best performance on all metrics 🥇

✅ Evaluation Metrics

Measured with:

Accuracy ✔️

Precision 🎯

Recall 🔁

F1 Score ⭐
