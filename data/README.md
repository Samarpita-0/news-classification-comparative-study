# Dataset

The dataset consists of news headlines classified into four categories:
Science and Technology, Business, Sports, and World News.

## Raw Data

| File | Description |
|---|---|
| Training_data_3.xlsx | Original training dataset |
| Test_data.xlsx | Original test dataset |

## Processed Data

| Preprocessing strategy | Training file | Test file |
|---|---|---|
| No preprocessing | train_none.csv | test_none.csv |
| Extreme preprocessing | train_extreme.csv | test_extreme.csv |
| Balanced preprocessing | train_optimum.csv | test_optimum.csv |

## Preprocessing Strategies

- **None:** Original headline text.
- **Extreme:** Aggressive text cleaning, stopword removal,
  digit removal, short-token filtering, and stemming.
- **Balanced:** Noise removal and selective text cleaning
  while preserving meaningful linguistic features.

## Data Source

The original training and test datasets were provided by the course
instructor for academic experimentation. The complete datasets are 
not included in this repository.

## Data Demonstration

This repository includes 10-row samples of each experimental
dataset to illustrate the data format and preprocessing strategies.

These samples are intended for demonstration only and are
insufficient to reproduce the reported experimental results.

## Preprocessing Examples

The following examples illustrate how the three preprocessing
strategies transform the same news headline. Text is truncated
for readability.

| No preprocessing | Extreme preprocessing | Balanced preprocessing | Topic |
|---|---|---|---|
| `<html> <body> News Headlines: ... Google Browser...` | news headlin googl browser may realiti... | google browser may reality... | Science and Technology |
| `<html> <body> News Headlines: ... UA Football...` | news headlin ua footbal cat special incent... | ua football cat special incentive... | Sports |
| `<html> <body> News Headlines: ... Toshiba...` | news headlin toshiba win hd dvd support... | toshiba wins hd dvd support... | Science and Technology |
