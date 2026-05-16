# 🎬 MOVIE_RECOMMENDATION_SYSTEM

A content-based Movie Recommendation System built using Python, Pandas, and Scikit-learn. This project recommends movies similar to a user's favorite movie by analyzing movie features such as genres, keywords, tagline, cast, and director.

---

## 📌 Project Overview

This project uses Natural Language Processing (NLP) techniques and cosine similarity to recommend movies based on similarity scores.

The system:

* Loads movie data from a CSV dataset
* Selects important movie features
* Combines text-based features
* Converts text into numerical vectors using TF-IDF Vectorization
* Calculates similarity scores using Cosine Similarity
* Recommends movies similar to the user's input movie

---

## 🚀 Features

* Content-based movie recommendation
* TF-IDF vectorization for text processing
* Cosine similarity for recommendation generation
* Handles missing values in dataset
* Finds closest matching movie names
* Simple and beginner-friendly implementation

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Difflib

---

## 📂 Project Structure

```bash
Movie-Recommendation-System/
│
├── movie recommendation (DMDW).ipynb
├── movies.csv
├── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/movie-recommendation-system.git
```

### 2. Navigate to the project folder

```bash
cd movie-recommendation-system
```

### 3. Install dependencies

```bash
pip install numpy pandas scikit-learn
```

---

## ▶️ How to Run

### Run the Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```bash
movie recommendation (DMDW).ipynb
```

---

## 🧠 Working Process

### Step 1: Load Dataset

The movie dataset is loaded into a Pandas DataFrame.

### Step 2: Select Important Features

The following features are used:

* genres
* keywords
* tagline
* cast
* director

### Step 3: Handle Missing Values

Null values are replaced with empty strings.

### Step 4: Combine Features

All selected text features are merged into a single column.

### Step 5: Convert Text to Vectors

TF-IDF Vectorizer converts textual data into numerical feature vectors.

### Step 6: Calculate Similarity

Cosine similarity is used to measure similarity between movies.

### Step 7: Recommend Movies

The system takes a movie name as input and recommends similar movies.

---

## 📸 Example Output

```text
Enter your favourite movie name: Avatar

Movies suggested for you:
1. Guardians of the Galaxy
2. John Carter
3. Star Trek
4. The Avengers
5. Interstellar
```

---

## 📊 Machine Learning Concepts Used

* Natural Language Processing (NLP)
* TF-IDF Vectorization
* Cosine Similarity
* Content-Based Filtering

---

## 🔮 Future Improvements

* Build a Streamlit web app interface
* Add collaborative filtering
* Improve recommendation accuracy
* Deploy the project online
* Add movie posters and ratings

---

## 🤝 Contributing

Contributions are welcome.
Feel free to fork this repository and submit pull requests.

---

## 📜 License

This project is for educational purposes only.

---

## 👨‍💻 Author

Abhishek Mishra
B.Tech CSE Student | ML & GenAI Enthusiast
