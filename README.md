# Netflix Shows & Movies

### NAME :SAM JOEL JOSHUA B
### REGISTER NUMBER :212225230242

## Aim :

To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

## Procedure / Algorithm :

1)Load dataset (netflix_titles.csv).

2)Count movies vs TV shows.

3)Group by country → top contributors.

4)Create pivot table (release year vs type).

5)Visualize with bar & line charts.

## Program :

### 1) Load and Explore the Dataset
```
import pandas as pd
df = pd.read_csv("netflix_titles.csv")
print("First 5 rows:")
print(df.head())

print("\nLast 5 rows:")
print(df.tail())

print("\nShape of dataset:")
print(df.shape)

print("\nColumn names:")
print(df.columns)

print("\nData types:")
print(df.dtypes)

print("\nDataset Information:")
df.info()

print("\nStatistical Summary:")
print(df.describe(include="all"))
```

### 2) Analyze Missing Values

```
print("\nMissing values in each column:")
print(df.isnull().sum())

print("\nMissing value percentage:")
missing_percentage = (df.isnull().sum() / len(df)) * 100
print(missing_percentage)

df["director"] = df["director"].fillna("Unknown")
df["country"] = df["country"].fillna("Unknown")
df["cast"] = df["cast"].fillna("Unknown")
df["rating"] = df["rating"].fillna("Not Rated")

print("\nMissing values after filling:")
print(df.isnull().sum())

df_no_missing = df.dropna(subset=["director", "country"])

print("\nDataset after removing missing director/country:")
print(df_no_missing.head())
```

### 3) Perform Data Indexing and Selection
```
movies = df[df["type"] == "Movie"]
print("\nOnly Movies:")
print(movies.head())

tv_shows = df[df["type"] == "TV Show"]
print("\nOnly TV Shows:")
print(tv_shows.head())

print("\nTitle, Country and Release Year:")
print(df.loc[:, ["title", "country", "release_year"]].head())

print("\nRows from index 100 to 120:")
print(df.loc[100:120])

movies_after_2018 = df[(df["type"] == "Movie") & (df["release_year"] > 2018)]
print("\nMovies released after 2018:")
print(movies_after_2018[["title", "release_year"]])

india_titles = df[df["country"].str.contains("India", case=False, na=False)]
print("\nTitles produced in India:")
print(india_titles[["title", "country"]])

us_tv_shows = df[
    (df["type"] == "TV Show") &
    (df["country"].str.contains("United States", case=False, na=False))
]
print("\nTV Shows from United States:")
print(us_tv_shows[["title", "country"]])

pg13_movies = df[
    (df["type"] == "Movie") &
    (df["rating"] == "PG-13")
]
print("\nMovies with PG-13 rating:")
print(pg13_movies[["title", "rating"]])
```
### 4) Create New Columns
```
df["Title Length"] = df["title"].str.len()

current_year = 2026
df["Movie Age"] = current_year - df["release_year"]

df["Is Recent Content"] = df["release_year"] >= 2020

longest_title = df.loc[df["Title Length"].idxmax(), "title"]

shortest_title = df.loc[df["Title Length"].idxmin(), "title"]

average_age = df["Movie Age"].mean()

oldest_content = df.loc[df["release_year"].idxmin(), "title"]

newest_content = df.loc[df["release_year"].idxmax(), "title"]

print("\nLongest Title:", longest_title)
print("Shortest Title:", shortest_title)
print("Average Content Age:", round(average_age, 2))
print("Oldest Content:", oldest_content)
print("Newest Content:", newest_content)
```
### 5) Perform Vectorized String Operations
```
print("\nTitles in Uppercase:")
print(df["title"].str.upper().head(10))

print("\nTitles in Lowercase:")
print(df["title"].str.lower().head(10))

print("\nLength of each title:")
print(df["title"].str.len().head(10))

love_titles = df[df["title"].str.contains("Love", case=False, na=False)]
print("\nTitles containing 'Love':")
print(love_titles["title"])

life_titles = df[df["title"].str.contains("Life", case=False, na=False)]
print("\nTitles containing 'Life':")
print(life_titles["title"])

the_titles = df[df["title"].str.startswith("The", na=False)]
print("\nTitles starting with 'The':")
print(the_titles["title"])

story_titles = df[df["title"].str.endswith("Story", na=False)]
print("\nTitles ending with 'Story':")
print(story_titles["title"])

df["Primary Genre"] = df["listed_in"].str.split(",").str[0].str.strip()

print("\nPrimary Genre:")
print(df[["title", "Primary Genre"]].head())
```
### 6) Perform Aggregation and Grouping
```
content_count = df.groupby("type")["title"].count()

print("\nNumber of Movies and TV Shows:")
print(content_count)

average_release_year = df.groupby("type")["release_year"].mean()

print("\nAverage Release Year by Content Type:")
print(average_release_year)

rating_count = df.groupby("rating")["title"].count().sort_values(ascending=False)

print("\nNumber of titles by Rating:")
print(rating_count)
```
### 7) Perform Frequency Analysis
```
country_count = (
    df["country"]
    .str.split(",")
    .explode()
    .str.strip()
    .value_counts()
)

print("\nTop 10 Countries:")
print(country_count.head(10))

director_count = (
    df["director"]
    .str.split(",")
    .explode()
    .str.strip()
    .value_counts()
)

print("\nTop 10 Directors:")
print(director_count.head(10))

genre_count = (
    df["listed_in"]
    .str.split(",")
    .explode()
    .str.strip()
    .value_counts()
)

print("\nTop 10 Genres:")
print(genre_count.head(10))
```
### 8) Create Pivot Tables
```
country_pivot = pd.pivot_table(
    df,
    index="country",
    columns="type",
    values="title",
    aggfunc="count",
    fill_value=0
)

print("\nMovies and TV Shows across Countries:")
print(country_pivot)

year_pivot = pd.pivot_table(
    df,
    index="release_year",
    columns="type",
    values="title",
    aggfunc="count",
    fill_value=0
)

print("\nMovies and TV Shows by Release Year:")
print(year_pivot)
```
### 9) Perform Hierarchical Indexing (MultiIndex)
```
multi_df = df.set_index(["country", "type"])

try:
    india_movies = multi_df.loc[("India", "Movie")]
    print("\nMovies from India:")
    print(india_movies[["title", "release_year"]])
except KeyError:
    print("\nNo Movies from India found.")

try:
    us_tv = multi_df.loc[("United States", "TV Show")]
    print("\nTV Shows from United States:")
    print(us_tv[["title", "release_year"]])
except KeyError:
    print("\nNo TV Shows from United States found.")
```
### 10) Combine DataFrames
```
movies_df = df[df["type"] == "Movie"]
tv_df = df[df["type"] == "TV Show"]

combined_df = pd.concat([movies_df, tv_df])

print("\nCombined DataFrame:")
print(combined_df.head())

title_director = df[["title", "director"]]

title_country = df[["title", "country"]]

merged_df = pd.merge(
    title_director,
    title_country,
    on="title"
)

print("\nMerged DataFrame:")
print(merged_df.head())
```
### 11) Analyze Netflix Additions Over Time
```
df["date_added"] = pd.to_datetime(df["date_added"], errors="coerce")

df["Year Added"] = df["date_added"].dt.year
df["Month Added"] = df["date_added"].dt.month_name()

year_added = (
    df.groupby(["Year Added", "type"])
    .size()
    .unstack(fill_value=0)
)

print("\nMovies and TV Shows Added Each Year:")
print(year_added)

month_added = (
    df.groupby(["Month Added", "type"])
    .size()
    .unstack(fill_value=0)
)

print("\nMovies and TV Shows Added Each Month:")
print(month_added)
```
### 12) Generate a Summary Report
```
top_country = country_count.idxmax()
top_country_count = country_count.max()

year_additions = df["Year Added"].value_counts()
highest_addition_year = year_additions.idxmax()
highest_addition_count = year_additions.max()

most_common_rating = df["rating"].value_counts().idxmax()

most_common_genre = genre_count.idxmax()

content_percentage = df["type"].value_counts(normalize=True) * 100

print("\n" + "=" * 50)
print("NETFLIX SUMMARY REPORT")
print("=" * 50)

print("\nCountry with highest Netflix content:")
print(top_country, "-", top_country_count, "titles")

print("\nYear with highest number of additions:")
print(highest_addition_year, "-", highest_addition_count, "titles")

print("\nMost common rating:")
print(most_common_rating)

print("\nMost common genre:")
print(most_common_genre)

print("\nPercentage of Movies and TV Shows:")
print(content_percentage.round(2))
```
```
print("\n" + "=" * 50)
print("OBSERVATIONS")
print("=" * 50)

print("1. The country with the highest number of Netflix titles is",
      top_country + ".")

print("2. The year with the highest number of Netflix additions is",
      str(highest_addition_year) + ".")

print("3. The most common rating category is",
      most_common_rating + ".")

print("4. The most common genre on Netflix is",
      most_common_genre + ".")

print("5. Netflix contains",
      round(content_percentage.get("Movie", 0), 2),
      "% Movies and",
      round(content_percentage.get("TV Show", 0), 2),
      "% TV Shows.")

print("6. Netflix has a larger collection of Movies than TV Shows."
      if content_percentage.get("Movie", 0) >
         content_percentage.get("TV Show", 0)
      else
      "6. Netflix has a larger collection of TV Shows than Movies.")

print("7. The dataset contains content from many different countries, "
      "showing Netflix's international content distribution.")
```


## Ouptut :

### 1) Load and Explore the Dataset

<img width="822" height="772" alt="image" src="https://github.com/user-attachments/assets/d6d008bd-6b09-458c-9753-4c99c1599b53" />

<img width="796" height="772" alt="Screenshot 2026-09-01 224501" src="https://github.com/user-attachments/assets/b9d4cb9a-1af6-4803-a474-6fd4fb7a3b16" />

<img width="812" height="633" alt="Screenshot 2026-09-01 224538" src="https://github.com/user-attachments/assets/861a9507-d5d2-4797-b91f-028f50a1310c" />

<img width="822" height="827" alt="Screenshot 2026-09-01 225435" src="https://github.com/user-attachments/assets/df6d3146-93b2-4122-9cfe-3a7c02714a99" />

### 2) Analyze Missing Values

<img width="366" height="640" alt="image" src="https://github.com/user-attachments/assets/fef49c19-7138-4015-9ad2-4228afd8159b" />

<img width="672" height="798" alt="image" src="https://github.com/user-attachments/assets/18b828c8-1ffd-4a27-9220-5993628ec5b7" />

<img width="786" height="435" alt="image" src="https://github.com/user-attachments/assets/f798d923-25d6-460e-be59-91a42976b563" />

### 3) Perform Data Indexing and Selection

<img width="807" height="772" alt="image" src="https://github.com/user-attachments/assets/c169ca3d-481b-4bc5-bc39-b10ed906d108" />

<img width="732" height="472" alt="image" src="https://github.com/user-attachments/assets/d06ef772-c999-4233-a7aa-0e2011e70e7f" />

### 4) Create New Columns

<img width="1171" height="125" alt="image" src="https://github.com/user-attachments/assets/f3827e73-238c-41b3-a5ad-46cfac201407" />

### 5) Perform Vectorized String Operations

<img width="477" height="833" alt="image" src="https://github.com/user-attachments/assets/47828c6d-465d-47dd-a3e1-e494971995b5" />

<img width="567" height="602" alt="image" src="https://github.com/user-attachments/assets/43120378-21b0-4851-a5bc-13ba23437596" />

<img width="586" height="832" alt="image" src="https://github.com/user-attachments/assets/2a9b46cc-fe5a-433e-a1d5-0e374e1361fe" />

<img width="711" height="445" alt="image" src="https://github.com/user-attachments/assets/a540a566-3e93-45f2-998f-732d073eedb1" />

### 6) Perform Aggregation and Grouping

<img width="406" height="657" alt="image" src="https://github.com/user-attachments/assets/5a972765-ce04-4a79-ad71-a77c8f0a09c7" />

### 7) Perform Frequency Analysis

<img width="437" height="810" alt="image" src="https://github.com/user-attachments/assets/d93aeb83-4c5f-4355-b15d-f140df28ae37" />

### 8) Create Pivot Tables

<img width="756" height="731" alt="image" src="https://github.com/user-attachments/assets/4a27e9c7-545b-4150-9557-7eec7eb1ee36" />

### 9) Perform Hierarchical Indexing (MultiIndex)

<img width="1115" height="808" alt="image" src="https://github.com/user-attachments/assets/da4b7c68-0f89-4bb9-8b04-852a369bab79" />

### 10) Combine DataFrames

<img width="823" height="776" alt="image" src="https://github.com/user-attachments/assets/83594970-6bec-4fa6-b1b8-1ce240792dc6" />

<img width="807" height="608" alt="image" src="https://github.com/user-attachments/assets/701cd8a3-c83e-4193-b7fd-83c816c0628f" />

### 11) Analyze Netflix Additions Over Time

<img width="381" height="710" alt="image" src="https://github.com/user-attachments/assets/e462df5c-2368-4300-afa8-a5ccb715a33a" />

### 12) Generate a Summary Report

<img width="532" height="462" alt="image" src="https://github.com/user-attachments/assets/79566f4c-a776-4869-8bd7-4513360e38b2" />

<img width="1152" height="236" alt="image" src="https://github.com/user-attachments/assets/f20eb576-d732-43f8-aec1-600fa68480e1" />

## Result :

Helps Netflix in content planning & investments.
