# Sales Data Analyzer

A menu-driven Python command-line program for loading, exploring, cleaning and visualizing data from a CSV file.

## Features

- Load a dataset from a CSV file
- View the first or last 5 rows, column names, data types and basic info
- Show rows with missing values, fill numeric gaps with the column mean, or drop incomplete rows
- Generate descriptive statistics, standard deviation and variance
- Create bar, line, scatter, pie, histogram and stack plots
- Save the last generated plot as an image

## Requirements

- Python 3
- pandas, numpy, matplotlib, seaborn

```bash
pip install pandas numpy matplotlib seaborn
```

## Usage

Save the script (for example as `sales_analyzer.py`) and run:

```bash
python sales_analyzer.py
```

Load a dataset (option 1) before using the other features.

| Option | Action |
|---|---|
| 1 | Load Dataset |
| 2 | Explore Data |
| 3 | Perform DataFrame Operations (not yet implemented) |
| 4 | Handle Missing Data |
| 5 | Generate Descriptive Statistics |
| 6 | Data Visualization |
| 7 | Save Visualization |
| 8 | Exit |

## Plot Types

| Choice | Plot | Columns needed |
|---|---|---|
| 1 | Bar | x and y |
| 2 | Line | x and y |
| 3 | Scatter | x and y |
| 4 | Pie | x only |
| 5 | Histogram | x only |
| 6 | Stack | x and y (both numeric) |

## Example

With a file `sales.csv`:

```csv
Month,Sales,Profit
Jan,1200,300
Feb,1500,420
Mar,1100,250
```

1. Choose `1` and enter `sales.csv`.
2. Choose `6`, then `1` (bar plot), with x = `Month` and y = `Sales`.
3. Close the plot window if one opens.
4. Choose `7` and enter `sales_chart.png`.

Column names are case-sensitive.

## Project Structure

- `SalesDataAnalyzer`: class that holds the data and handles exploration, cleaning, statistics and plotting
- `main()`: the interactive menu

## Known Limitations

- Menu option 3 does nothing yet.
- "Replace missing values with a specific value" (option 4 → 4) does nothing because the menu never asks for the value.
- A non-numeric entry in a submenu stops the program with an error.
- A wrong column name in a plot can also stop the program.
- The stack plot uses the row number on the horizontal axis and stacks both chosen columns.
