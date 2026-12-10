# Rotten Tomatoes Critic Review Analysis

## Project overview

This project explores how critic reviews labelled Fresh or Rotten differ in their language, sentiment, and recurring themes. It also compares movie-level Tomatometer and audience ratings by genre and examines critic–publisher connections.

The reviews are written by professional critics. The results describe critic reviews; they do not represent audience social-media posts or customer reviews.

## Dataset

The project uses the Rotten Tomatoes movies and critic reviews dataset from [Kaggle](https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset).

The notebook uses two CSV files:

- `rotten_tomatoes_critic_reviews.csv`
- `rotten_tomatoes_movies.csv`

The CSV files are not included in this repository. Download them from the dataset source and upload them to the Colab session before running the notebook.

## Methods

- Data quality checks, duplicate removal, and review-to-movie matching
- Text cleaning, tokenization, stopword removal, and lemmatization
- Part-of-speech tagging and named-entity recognition
- Sentiment analysis with VADER and TextBlob
- Topic modeling with LDA and NMF
- Genre analysis of the difference between audience and Tomatometer ratings
- Critic–publisher bipartite network analysis using degree centrality
- Visualizations of sentiment, language features, topics, ratings, genres, and network connections

## Sample and results

The text analysis uses a reproducible, balanced sample of 10,000 reviews: 5,000 Fresh and 5,000 Rotten.

- VADER agreed with the Fresh/Rotten label for 63.2% of its non-neutral predictions (8,581 reviews).
- TextBlob agreed for 64.4% of its non-neutral predictions (7,720 reviews).
- Movie-level critic and audience ratings had a positive correlation of 0.654.
- The average audience-minus-critic rating gap was −0.2 points across 17,388 movies with both ratings and genre data.
- By genre, the largest positive average gap was for Faith & Spirituality (+6.5 points); the largest negative gap was for Documentaries (−7.7 points).
- In the critic–publisher network, Kam Williams was connected to 42 publishers, and Little White Lies was connected to 308 critics.

The sentiment agreement figures exclude neutral predictions. Genre summaries include only genres represented by at least 50 movies.

## How to run

1. Open the `.ipynb` notebook in Google Colab.
2. Upload both CSV files to the Colab session.
3. Run the notebook cells from top to bottom.

## Limitations

The review sample was deliberately balanced, so its Fresh/Rotten proportions do not reflect the full dataset. Sentiment tools can miss nuance, irony, and sarcasm; POS, NER, and topic-model outputs can also contain errors. The network represents critic–publisher review relationships, not direct social interactions or influence. These results are exploratory and do not establish causes or predict commercial success.
