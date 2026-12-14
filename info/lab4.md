# Lab Work No. 4. Data Analysis and Visualization

> **Ten minutes:** take the annotation from lab work No. 2, add one variant column, sort it, filter it, plot a histogram, and save the table and the figure.

## What you get

- a `DataFrame` with the path columns plus the variant column;
- a saved table and a saved histogram;
- a terminal command: `--csv`, `--output_csv`, `--output_plot` and variant parameters.

## Theory: the minimum

`pandas` reads a CSV into a table (`DataFrame`) and lets you work with it like a spreadsheet:

```py
import pandas as pd

df = pd.read_csv("annotation.csv")
df.columns = ["Absolute Path", "Relative Path"]
df["Height"] = df["Absolute Path"].apply(get_height)
df = df.sort_values("Height", ascending=True)
```

Useful: `df.shape`, `df.describe()`, `df[df[col] >= x]`, `df.to_csv(path, index=False)`.

## Task

1. Build a `DataFrame` from the lab No. 2 annotation: two columns — absolute and relative path.
2. Name the columns so the names describe the content.
3. Add the variant column.
4. Implement sorting by that column.
5. Implement filtering by that column.
6. Plot a histogram of that column (matplotlib) for **all sorted** data, with labels on axes and the figure.
7. Save the table and the figure.

## Style rules

1. PEP8. 2. Functions/classes, one job per function. 3. Type hints and docstrings. 4. Separate modules. 5. Entry point under `if __name__ == "__main__":`. 6. Exception handling.

Details with examples: [lab_guide.md](lab_guide.md).

## Variants

"All channels" = one number for the whole image. "Each channel" = three numbers (r, g, b), and three curves on the plot.

| # | Column | Plot |
|---|---|---|
| 1 | image height | histogram |
| 2 | image width | histogram |
| 3 | area (width × height) | histogram |
| 4 | mean brightness over all channels | histogram |
| 5 | mean brightness per channel (r, g, b) | 3 curves |
| 6 | dominant colour from channel means | colour histogram |
| 7 | orientation: portrait / landscape / square | orientation histogram |
| 8 | brightness range (max−min) over all channels | histogram |
| 9 | brightness range per channel (r, g, b) | 3 curves |
| 10 | aspect ratio (width / height or the other way) | histogram |
| 11 | number of audio samples | histogram |
| 12 | duration (samples / sample rate) | histogram |
| 13 | minimum amplitude (absolute value) | histogram |
| 14 | maximum amplitude (absolute value) | histogram |
| 15 | mean amplitude (absolute value) | histogram |
| 16 | amplitude range (max−min) | histogram |
| 17 | share of samples above a threshold | histogram |
| 18 | share of samples below a threshold | histogram |
| 19 | share of zero samples | histogram |
| 20 | share of non-zero samples | histogram |

## Pitfalls

- Items 4 and 8: one value per image, not per channel.
- Items 5 and 9: three values, three curves.
- Item 7: decide orientation by comparing width and height, not by the file name.
- Plot the **sorted** data, not the original order.

## How to check it works

- Row count of the new table equals the annotation row count.
- `df[col].isna().sum() == 0` — nothing lost.
- The table and the figure are saved and openable.
- The filter returns no more rows than the input.

## Useful links

- [Pandas (doc)](https://pandas.pydata.org/docs/)
