# 📝 Sentiment Analysis on Blibli App Reviews

Proyek ini bertujuan untuk mengklasifikasikan sentimen pengguna terhadap aplikasi **Blibli (com.gdn.blibli.mta)** berdasarkan review dari **Google Play Store**, menggunakan machine learning dan deep learning.

> ✅ Proyek ini merupakan bagian dari **Machine Learning Engineer Path by Dicoding Indonesia**, khususnya dalam course **Belajar Fundamental Deep Learning**.

---

## 📥 Data Collection

- Data dikumpulkan menggunakan library `google-play-scraper` dari Google Colab
- Jumlah review: ±12.000 ulasan pengguna aplikasi Blibli
- Bahasa: Indonesia
- Format: JSON → DataFrame → CSV (`blibli_seller_scraping.csv`)

---

## 🔍 Preprocessing

Beberapa tahapan pembersihan teks:
- Lowercasing
- Menghapus angka, tanda baca, HTML, emoji
- Stopword removal (Indonesia)
- Stemming menggunakan **Sastrawi**
- Tokenisasi

---

## 🤖 Modeling

Dua pendekatan dilakukan:
1. **TF-IDF + Random Forest**
2. **Word2Vec + SVM**
3. (Opsional) **Neural Network (Keras Sequential)**

### ✨ Evaluasi Model:
- **Akurasi**
- **F1-Score**
- **Confusion Matrix**
- **Classification Report**

---

## 📈 Hasil Akhir

Model terbaik mampu mengklasifikasikan review pengguna ke dalam label sentimen (positif, negatif, netral) dengan **akurasi di atas 80%**, tergantung preprocessing dan model yang digunakan.

---

## 🛠️ Tools & Teknologi

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- NLP: Sastrawi, NLTK, Gensim, Emoji
- Machine Learning: Scikit-learn, Word2Vec, RandomForest, SVM
- Deep Learning: TensorFlow, Keras
- Deployment-ready: `joblib`, `load_model`, `TF-IDF vectorizer`
