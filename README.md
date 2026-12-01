# 🎬 Movie Recommender System

A movie recommendation web application that helps users discover movies based on their interests. Users can search for movies, explore trending and popular titles, view movie details, and discover similar movies through a recommendation system.

The project combines **Machine Learning, FastAPI, Streamlit, and The Movie Database (TMDB) API** to provide an interactive movie discovery experience.

## ✨ Features

- **Movie Search:** Search for movies using keywords and movie titles.
- **Trending Movies:** Explore currently trending movies.
- **Popular Movies:** Browse popular, top-rated, upcoming, and now-playing movies.
- **Movie Details:** View movie posters, release dates, genres, and descriptions.
- **Similar Movie Recommendations:** Discover movies with similar content using TF-IDF and cosine similarity.
- **Genre-Based Recommendations:** Find additional movies belonging to the selected movie's genre.
- **Interactive Interface:** Browse movies through a simple Streamlit interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Frontend and user interface |
| FastAPI | Backend API |
| Scikit-learn | TF-IDF and similarity calculations |
| Pandas | Dataset processing |
| NumPy | Numerical operations |
| TMDB API | Movie information and posters |
| Pickle | Storing trained recommendation resources |

## 🧠 How It Works

The application uses a content-based recommendation approach.

1. The user searches for a movie.
2. The application retrieves movie information from the TMDB API.
3. The backend uses a preprocessed movie dataset and TF-IDF matrix.
4. Cosine similarity is calculated to identify movies with similar content.
5. The application displays recommended movies along with their posters.
6. Genre-based recommendations provide additional movies to explore.

### Recommendation Techniques

**1. TF-IDF (Term Frequency-Inverse Document Frequency)**

TF-IDF converts textual movie information into numerical vectors. These vectors help identify similarities between movies.

**2. Cosine Similarity**

Cosine similarity measures the similarity between movie vectors. Movies with higher similarity scores are considered more relevant recommendations.

**3. Genre-Based Recommendation**

The application also retrieves movies belonging to the selected movie's genre using TMDB.

## 📁 Project Structure

```text
Movie_Recommender/
│
├── app.py                  # Streamlit frontend
├── main.py                 # FastAPI backend
│
├── movies_metadata.csv     # Movie dataset
│
├── df.pkl                  # Processed movie DataFrame
├── indices.pkl             # Movie index mapping
├── tfidf.pkl               # TF-IDF vectorizer
├── tfidf_matrix.pkl        # TF-IDF feature matrix
│
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/RehanYusuf/Movie_Recommender.git
```

### 2. Navigate to the Project

```bash
cd Movie_Recommender
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure TMDB API

The project requires a TMDB API key to retrieve movie information.

1. Create an account on [The Movie Database](https://www.themoviedb.org/).
2. Generate an API key from your account settings.
3. Create a `.env` file in the project root directory.

Add the following:

```env
TMDB_API_KEY=your_tmdb_api_key
```

Replace `your_tmdb_api_key` with your actual API key.

### 6. Start the FastAPI Backend

Open a terminal and run:

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI documentation:

```text
http://127.0.0.1:8000/docs
```

### 7. Start the Streamlit Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔌 API Endpoints

The FastAPI backend provides the following endpoints:

| Endpoint | Description |
|---|---|
| `/health` | Check backend status |
| `/home` | Retrieve movie listings |
| `/tmdb/search` | Search for movies |
| `/movie/id/{tmdb_id}` | Retrieve movie details |
| `/recommend/genre` | Get genre-based recommendations |
| `/recommend/tfidf` | Get TF-IDF recommendations |
| `/movie/search` | Get movie details and combined recommendations |

## 🎯 Project Objectives

- Understand content-based recommendation systems.
- Implement TF-IDF and cosine similarity.
- Learn how to build REST APIs using FastAPI.
- Connect a frontend application with a backend API.
- Integrate third-party APIs into a Python application.
- Build an end-to-end machine learning project.

## 👨‍💻 Author

**Yusuf Rehan**

- GitHub: [@RehanYusuf](https://github.com/RehanYusuf)
- LinkedIn: [Yusuf Rehan](https://www.linkedin.com/in/yusuf-rehan-10a611253/)

---

If you find this project interesting, consider giving the repository a star!

