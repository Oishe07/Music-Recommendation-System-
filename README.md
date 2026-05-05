# Music Recommendation System with Audio Features and Web Dashboard

This project implements an end-to-end music recommendation system using machine learning techniques and an interactive web interface. It is designed to recommend songs based on audio features and provide a real-time user experience through a dashboard.

## Overview

The system recommends songs using audio features such as danceability, energy, valence, and tempo. It supports multiple recommendation modes, allowing users to explore music based on different preferences.

An interactive web application is built using Dash, enabling users to search for songs, artists, moods, and genres, and view recommendations in real time.

## Dataset

The project uses the Spotify Dataset (1921–2020), which includes:

* Over 170,000 songs
* Audio features for each track
* Genre-level aggregated data

Dataset link:
https://www.kaggle.com/datasets/yamaerenay/spotify-dataset-1921-2020-160k-tracks

## Methodology

The system follows a structured pipeline:

* Data preprocessing (cleaning, filtering, sampling)
* Feature scaling using StandardScaler
* Clustering songs using K-Means (mood-based grouping)
* Similarity computation using cosine similarity
* On-demand recommendation generation

## Recommendation Modes

The system provides four recommendation methods:

* **By Song** – finds similar songs using cosine similarity
* **By Artist** – returns top songs by selected artist
* **By Mood** – groups songs using K-Means clustering
* **By Genre** – matches songs based on genre features

## Web Application

A web dashboard is built using Dash and Plotly:

* Interactive UI with dropdown selections
* Song cards displaying album artwork
* 30-second audio preview using Deezer API
* Popularity comparison charts
* Real-time recommendation results

## API Integration

The system integrates the Deezer API to enhance user experience:

* Provides song preview audio
* Displays album cover images
* Includes direct links to songs

No API key is required.

## Implementation

Technologies used:

* Python
* Pandas, NumPy
* Scikit-learn
* Dash (Plotly)
* Requests (API calls)

## How to Run

Install dependencies:
pip install dash pyngrok requests scikit-learn plotly pandas

Run the script:
python Music_Recommendation_System_Deezer.py

Then open the local server or generated public URL.

## Results

The system successfully generates recommendations across multiple modes and provides an interactive music exploration experience.

It also optimizes memory usage by computing similarity on demand instead of storing large matrices.

## Project Structure

* `notebooks/` – development and experimentation
* `app/` – dashboard implementation
* `data/` – dataset files

## Conclusion

This project demonstrates how machine learning and web technologies can be combined to build a complete music recommendation system. It highlights practical challenges such as scalability, real-time interaction, and API integration.
