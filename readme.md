# Movie-Recommendation-WebApp

Movie-Recommendation-WebApp is an advanced movie/series recommender system powered by Machine Learning and Streamlit. It helps users find what to watch next based on taste, mood, or smart content similarity.

## 🔧 Features

- Content-based recommendations using NLP
- Mood-based movie filters
- Smart “You May Also Like…” fallback
- Watchlist download
- Filter by platform, genre, and year

## 📊 Tools Used

- Python
- Streamlit
- scikit-learn
- Pandas
- Altair / Matplotlib
- Jupyter Notebook (for EDA)

## 🚀 Run Locally

```bash
git clone https://github.com/arju3610/Movie_recommendation.git
cd Movie-Recommendation-WebApp-main
pip install -r requirement.txt
streamlit run app/app.py
```

## Deploy to Render

This repository includes a `render.yaml` blueprint for deploying the Streamlit app as a Render Web Service.

1. Push the repository to GitHub.
2. In Render, choose **New > Blueprint** and select the repository.
3. Apply the blueprint. It installs `Movie-Recommendation-WebApp-main/requirement.txt` and starts Streamlit on Render's `$PORT`.

If creating the service manually, use:

```text
Build Command: pip install -r Movie-Recommendation-WebApp-main/requirement.txt
Start Command: streamlit run Movie-Recommendation-WebApp-main/app/app.py --server.address 0.0.0.0 --server.port $PORT
```
