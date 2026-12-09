# Data Analysis using NumPy and Pandas

A Python assignment that practises the core operations of NumPy and Pandas: array creation and slicing, Series indexing, and DataFrame exploration and manipulation. It uses small datasets (temperature readings, student marks and sales transactions).

## Contents

### 1. NumPy Array Operations

Analysis of daily average temperatures (°C) recorded over two weeks.

- Created a 1D array `temperatures_w1` for Week 1 and inspected its `shape`, `dtype` and `size`.
- Converted Celsius to Fahrenheit with `F = C * 9/5 + 32` and computed the max, min and mean.
- Sliced the week into the first three days, the weekend (last two days) and the middle three days.
- Built a 2D array `temperatures` (one row per week), inspected it, and extracted each week and the weekend of both weeks.

| Result (Week 1, °F) | Value |
|---|---|
| Maximum | 78.98 |
| Minimum | 69.44 |
| Mean | 74.38 |

### 2. Pandas Series

A `marks` Series with the custom index `Rank1` to `Rank5`.

- Accessed values by position with `iloc` and by label with `loc`.
- Filtered with a boolean mask (marks greater than 90).
- Modified the Rank1 mark to 100, removed the last rank and computed CGPA by dividing the marks by 10.

### 3. Pandas DataFrame

A `transactions` DataFrame with 10 records (`TransactionID`, `ProductCategory`, `Region`, `Amount`).

- **Exploration:** `head`, `tail`, `shape`, `columns` and `dtypes`, column selection, `iloc` for the last 3 columns, conditional filtering (North region with amount over 200), `value_counts`, `unique` and `groupby` with mean.
- **Manipulation:** updated the amount for TransactionID 102 to 165, added a `Discount` column (10% of `Amount`), removed the row for TransactionID 109 and dropped the `Discount` column.

| Region | Mean Amount |
|---|---|
| East | 375.0 |
| North | 287.5 |
| South | 250.0 |
| West | 190.0 |

## Concepts Covered

| Library | Topics |
|---|---|
| NumPy | `np.array`, `shape`, `dtype`, `size`, vectorised arithmetic, `max` / `min` / `mean`, 1D and 2D slicing |
| Pandas Series | custom index, `iloc`, `loc`, boolean masking, element-wise operations |
| Pandas DataFrame | creation from a dict, `head` / `tail`, column selection, `iloc`, boolean filtering, `value_counts`, `unique`, `groupby`, adding and dropping columns and rows |

## Tech Stack

- Python 3
- NumPy
- Pandas
- Jupyter Notebook

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```
2. Install the dependencies:
   ```bash
   pip install numpy pandas jupyter
   ```
3. Open the notebook and run all cells:
   ```bash
   jupyter notebook Python_DA_Assignment_1.ipynb
   ```

## Project Structure

```
.
├── Python_DA_Assignment_1.ipynb   # Notebook with all solutions
└── README.md
```

## Author

**Sudeepth Sasikumar**
B.Tech Computer Science, Vidya Academy of Science and Technology, Thrissur
