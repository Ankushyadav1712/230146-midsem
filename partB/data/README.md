# Dataset: MovieLens 100k

## Source
- **Provider:** GroupLens Research, University of Minnesota
- **URL:** https://grouplens.org/datasets/movielens/100k/
- **Direct Download:** https://files.grouplens.org/datasets/movielens/ml-100k.zip

## Description
The MovieLens 100k dataset contains **100,000 ratings** (1–5 scale) from **943 users** on **1,682 movies**. Each rating includes a **Unix timestamp** indicating when the rating was given.

## How to Obtain
The dataset was downloaded using:
```bash
curl -L -o ml-100k.zip "https://files.grouplens.org/datasets/movielens/ml-100k.zip"
unzip ml-100k.zip -d partB/data/
```

## Files Used
- `ml-100k/u.data` — Main ratings file with columns: `user_id`, `item_id`, `rating`, `timestamp` (tab-separated)
- `ml-100k/u.item` — Movie metadata (title, release date, genres)

## How It Is Used
- **Task 2.1:** Dataset loading and preprocessing (chronological train/test split per user)
- **Task 2.2:** Training the temporal collaborative filtering model from Koren (2009)
- **Task 2.3:** Evaluating RMSE and creating result visualizations
- **Task 3.1:** Running ablation experiments on model components
- **Task 3.2:** Constructing failure mode scenarios

## License
This dataset is provided for research and educational purposes by GroupLens Research. See the original README in `ml-100k/README` for full terms.
