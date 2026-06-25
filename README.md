# 🎬 Movie Recommendation System

A full-stack AI-powered Movie Recommendation System built using **Python**, **FastAPI**, and **Streamlit**. The application recommends movies based on **TF-IDF similarity** and **genre-based filtering** while providing detailed movie information, posters, trailers, ratings, and a personalized watchlist.

---

## 📌 Features

- 🔍 Search movies by title
- 🎯 TF-IDF based movie recommendations
- 🎭 Genre-based recommendations
- 🖼️ Movie posters and backdrop images
- 🎬 Direct trailer search on YouTube
- ⭐ Rate movies
- ❤️ Add movies to Favorites
- 📄 Detailed movie information
- 🏠 Trending, Popular, Top Rated, Upcoming Movies
- 📚 Personalized Watchlist
- ⚡ FastAPI REST APIs
- 🎨 Interactive Streamlit UI

---

## 🛠️ Tech Stack

### Frontend
- Streamlit

### Backend
- FastAPI
- Uvicorn

### Machine Learning
- TF-IDF Vectorizer
- Cosine Similarity
- Scikit-learn

### Libraries
- Pandas
- NumPy
- Requests
- Pickle
- Pillow

### Dataset
- TMDB Movie Dataset
- Movie Metadata
- Ratings Dataset

---

## 📂 Project Structure

```
movie-rec-main/
│
├── app.py                 # Streamlit Frontend
├── main.py                # FastAPI Backend
├── requirements.txt
├── movies.ipynb
├── movies_metadata.csv
├── ratings.csv
├── df.pkl
├── tfidf.pkl
├── tfidf_matrix.pkl
├── indices.pkl
├── favorites.json
├── watchlist.json
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/VarunAtole/movie-rec-main.git
```

```bash
cd movie-rec-main
```

---

### Create Virtual Environment

Windows

```bash
python -m venv .venv
```

Activate

```bash
.venv\Scripts\activate
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Backend

```bash
uvicorn main:app --reload
```

Backend URL

```
http://127.0.0.1:8000
```

Swagger API Documentation

```
http://127.0.0.1:8000/docs
```

---

## ▶️ Run Frontend

Open another terminal

```bash
streamlit run app.py
```

Frontend URL

```
http://localhost:8501
```

---

## 🔄 System Workflow

1. User searches for a movie.
2. Streamlit sends an API request to FastAPI.
3. FastAPI processes the request.
4. TF-IDF similarity is calculated.
5. Similar movies are retrieved.
6. TMDB API fetches posters and movie details.
7. Results are returned as JSON.
8. Streamlit displays recommendations.

---

## 🧠 Recommendation Techniques

### TF-IDF Recommendation

The system converts movie descriptions into numerical vectors using TF-IDF Vectorization and computes Cosine Similarity to recommend similar movies.

### Genre-Based Recommendation

Movies having similar genres are recommended to the user for better personalization.

---

## 📷 Application Features

- Movie Search
- Movie Details
- Poster Display
- Movie Overview
- Genre Information
- Release Date
- Similar Movies
- Genre Recommendations
- Favorites
- Movie Rating
- YouTube Trailer Search

---

## 📸 Screenshots

Add screenshots here after running the project.

Example:

```
screenshots/
├── home.png
├── search.png
├── details.png
├── recommendations.png
```

---

## 🚀 Future Enhancements

- User Authentication
- User Profiles
- Collaborative Filtering
- Deep Learning Recommendations
- Voice Search
- Watch History
- Movie Reviews
- Dark Mode
- Cloud Deployment
- Docker Support

---

## 📈 Learning Outcomes

This project demonstrates:

- REST API Development
- Machine Learning Integration
- Recommendation Systems
- FastAPI Backend Development
- Streamlit Frontend Development
- API Communication
- JSON Handling
- TMDB API Integration
- Git & GitHub Version Control

---

## 👨‍💻 Author

**Varun Atole**

BE Artificial Intelligence & Data Science

GitHub:
https://github.com/VarunAtole

---

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.
