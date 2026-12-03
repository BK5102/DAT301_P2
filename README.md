# DAT301_P2
DAT301 Project 2 using Amazon dataset 
# DAT301 P2: Amazon Popular Books, Ratings & Prices

Data wrangling and cleaning for our DAT301 project, done in `pandas`.
This repo has the cleaned datasets and the notebook that produced them, so everyone can go straight to the analysis and visualizations without re-cleaning the raw data.

---

## 1. Research questions

1. Do average ratings differ across genres?
2. Within each genre, is rating correlated with price (`final_price`)?
3. Does genre change the rating-price relationship?
4. Does seller type (Amazon vs third-party) relate to price?
5. Which genres have the most consistent or inconsistent ratings? (one combined graph of all 12 genres, plus an animated version for the slides)

---

## 2. Raw data

- Source: [luminati-io/Amazon-popular-books-dataset](https://github.com/luminati-io/Amazon-popular-books-dataset)
- 2,269 Amazon books, each with 10,000+ reviews, scraped in December 2021 (40 columns)
- Loaded directly from GitHub in the notebook:

```python
url = "https://raw.githubusercontent.com/luminati-io/Amazon-popular-books-dataset/main/Amazon_popular_books_dataset.csv"
raw = pd.read_csv(url)
```

The raw file is **not** stored in this repo.

---

## 3. Files in this repo

| File | What it is |
|---|---|
| `README.md` | This file |
| `Datawrangling.pdf` | The data wrangling and cleaning notebook (run top to bottom to reproduce everything) |
| `books_clean.csv` | Cleaned data, **one row per book title**. Use for rating-only questions (Q1, Q5) |
| `books_priced_clean.csv` | Cleaned data, **one row per book title that has a price**. Use for any question involving price (Q2, Q3, Q4) |
| `genre_rating_summary.csv` | **One row per genre**: number of books, mean rating, standard deviation of rating. Use for Q1 and Q5 |
| `Q3_rating_price_by_genre.ipynb` | Q3 analysis: rating vs price inside each genre, and whether the slopes differ by genre (loads `books_priced_clean.csv` from this repo) |
| `q3_correlation_by_genre.png` | Q3 graph 1: Spearman correlation between rating and price for each of the 12 genres |
| `q3_scatter_by_genre.png` | Q3 graph 2: rating vs price scatter for each genre |
| `Q5_rating_consistency.ipynb` | Q5 analysis: most vs least consistent genres (loads `genre_rating_summary.csv` from this repo) |
| `q5_rating_spread.png` | Q5 graph: rating standard deviation for all 12 genres, fiction highlighted (still image) |
| `q5_rating_spread.gif` | Q5 graph, animated (for the Google Slides deck: Insert → Image → Upload) |

> Start from the three CSV files. There is no need to re-run the cleaning to make charts.

### How to load them

```python
import pandas as pd

books  = pd.read_csv("books_clean.csv")            # Q1, Q5
priced = pd.read_csv("books_priced_clean.csv")     # Q2, Q3, Q4
genre_summary = pd.read_csv("genre_rating_summary.csv")
```

**Which table for which question**

| Question | Table | Why |
|---|---|---|
| Q1: ratings differ by genre | `books_clean.csv` or `genre_rating_summary.csv` | Rating only, so keeps books that have no price |
| Q2: rating vs price per genre | `books_priced_clean.csv` | Needs both rating and price |
| Q3: genre changes the relationship | `books_priced_clean.csv` | Same as Q2, compared across genres |
| Q4: seller type vs price | `books_priced_clean.csv` | Uses `seller_type` |
| Q5: consistent vs inconsistent genres | `genre_rating_summary.csv` | Uses `std_rating` (low = consistent, high = inconsistent) |

**Do not use `final_price` from `books_clean.csv` for price analysis.** Many of its rows have no price and it holds one edition per title. Use `books_priced_clean.csv` for anything involving price.

---

## 4. Column guide

### `books_clean.csv`
| Column | Meaning |
|---|---|
| `asin` | Amazon product ID of the edition kept for this title |
| `title` | Book title (one row per title) |
| `rating` | Average star rating, out of 5 (float) |
| `final_price` | Price of that edition in USD (can be missing) |
| `reviews_count` | Number of reviews |
| `seller_name` | Seller of that edition |
| `availability` | Stock text from Amazon (can be missing) |
| `genre` | Top-level genre |

### `books_priced_clean.csv`
| Column | Meaning |
|---|---|
| `title` | Book title (one row per title) |
| `genre` | Top-level genre (one genre per title) |
| `rating` | Average star rating, out of 5 (float) |
| `reviews_count` | Number of reviews |
| `final_price` | **Median price across the title's editions** (USD) |
| `num_editions` | How many editions of the title had a price |
| `soldBy_amazon` | Share of those editions sold by Amazon (0 to 1) |
| `seller_type` | `"Amazon"` if `soldBy_amazon >= 0.5`, otherwise `"Third-party"` |
| `price_outlier` | `True` for the top 1% of prices (mostly boxed sets) |
| `log_price` | Natural log of `final_price`. Useful for skewed plots and correlations |
| `mean_rating` | Mean rating of the title's genre |
| `std_rating` | Standard deviation of rating in the title's genre |

### `genre_rating_summary.csv`
| Column | Meaning |
|---|---|
| `genre` | Genre name |
| `n_books` | Number of books in that genre |
| `mean_rating` | Mean rating (Q1) |
| `std_rating` | Standard deviation of rating (Q5) |

---

## 5. Cleaning steps (what the notebook does)

1. **Load** the raw CSV from the GitHub raw URL (2,269 rows x 40 columns).
2. **Keep only 8 columns:** `asin`, `title`, `categories`, `rating`, `final_price`, `reviews_count`, `seller_name`, `availability`. The other columns were empty, constant (for example `currency`, `domain`), or not relevant to rating and price.
3. **Inspect the data.** No exact duplicate rows and no repeated ASINs. `final_price` is missing in about 39% of rows (877).
4. **Convert `rating`** from text (`"4.6 out of 5 stars"`) to a float.
5. **Extract `genre`** from the `categories` column. It is a JSON list stored as text, for example `["Books", "Children's Books", "Literature & Fiction"]`. We use element 1 (the top-level genre).
6. **Remove 1 non-book item.** *VTech Musical Rhymes Book* is categorized under Toys & Games, not Books. It was the only row in the genre "Learning & Education".
7. **Handle duplicate editions.** The same book appears several times as different editions (paperback, hardcover, and so on) with the same rating and review count. Left alone, they would be counted multiple times in genre averages.
   - `books`: one row per title, keeping the edition with the most reviews (**1,600** titles).
   - `priced`: only rows with a price, one row per title, using the **median** price across editions (**1,135** titles).
8. **Assign one genre per title.** Some editions of the same book are listed under different categories (for example *12 Rules for Life* appears under both Business & Money and Health). Each title takes the genre of its most-reviewed edition. This affected 34 titles and prevents any title being counted in two genres.
9. **Missing prices are dropped for price questions only, not filled in.** Missing prices are mostly listings with no purchasable copy, so they are not random. Filling them with the mean would distort the rating-price correlation. Rating-only questions keep these books.
10. **Create `seller_type`** (Amazon vs third-party) as a stand-in for the seller question (see Limitations).
11. **Flag price outliers** instead of deleting them. The top 1% of prices are marked in `price_outlier`. The most extreme is a $132.99 Harry Potter boxed set. The top five are all multi-book sets. Run the correlations with and without them. `log_price` is also included.
12. **Filter by genre size** (there is no year column to filter on). Keep only genres with at least **25 priced titles** (`MIN_BOOKS = 25`) so correlations are not based on a handful of books. Result: **12 genres**, `books_f` = **1,388** rows, `priced_f` = **973** rows.
13. **Build summary tables:** per-genre rating mean, standard deviation and count (Q1, Q5), rating-price correlation by genre (Q2), merge of the genre stats back onto each book, and a pivot table of median price by genre and seller type (Q4).
14. **Final checks:** no missing values in the columns we use, no duplicate titles, rating range 3.4 to 4.9, price range $1.99 to $132.99.
15. **Save** the three CSV files.

### Genres kept (12)
Literature & Fiction, Children's Books, Mystery, Thriller & Suspense, Teen & Young Adult, Biographies & Memoirs, Politics & Social Sciences, Business & Money, Christian Books & Bibles, Health, Fitness & Dieting, Self-Help, Science Fiction & Fantasy, Crafts, Hobbies & Home

---

## 6. Suggested next steps (visualizations and analysis)

| Q | Idea |
|---|---|
| 1 | Bar chart of mean rating by genre. Test differences with ANOVA or Kruskal-Wallis (ratings are discrete and skewed) |
| 2 | Scatter plot of rating vs price for each genre, plus the correlation per genre |
| 3 | **Done**, see `Q3_rating_price_by_genre.ipynb` |
| 4 | Box plot of `final_price` by `seller_type`, overall and by genre |
| 5 | **Done**, see section 7 and `Q5_rating_consistency.ipynb` |

Tips:
- Small genres (about 25 to 30 books) give noisy correlations, so be careful reading too much into a single genre.
- Show price results with and without `price_outlier == True`, or use `log_price`.

---

## 7. Results

### Q5: Which genres have the most consistent or inconsistent ratings?

Consistency is measured with the standard deviation of ratings in each genre (lower = more consistent). Notebook: `Q5_rating_consistency.ipynb`.

![Rating spread by genre, animated](q5_rating_spread.gif)

Still version: [`q5_rating_spread.png`](q5_rating_spread.png). Orange = fiction, grey = mixed (Children's Books), navy = non-fiction.

- **Least consistent:** Mystery, Thriller & Suspense (0.193), Literature & Fiction (0.188), Science Fiction & Fantasy (0.181), Biographies & Memoirs (0.181), Teen & Young Adult (0.175). **4 of these 5 are fiction**; Biographies & Memoirs is the one non-fiction exception.
- **Most consistent:** Business & Money (0.079), Self-Help (0.084), Christian Books & Bibles (0.085), Crafts, Hobbies & Home (0.095), Children's Books (0.102). Practical non-fiction plus Children's Books.
- Fiction genres average a std of 0.184 vs 0.113 for non-fiction. Genres with a lower average rating spread more (Spearman ρ = −0.71 across the 12 genres, p = 0.01).
- **Limitations:** ratings cannot go above 5, so genres with very high averages (Children's Books, 4.81) have less room to spread out. Small genres (29 to 31 books) give less reliable standard deviations. Fiction / non-fiction is our own grouping, and Children's Books mixes both. All books have 10,000+ reviews, so results describe popular books only.
