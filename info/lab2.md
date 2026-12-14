# Lab Work No. 2. Web Scraping

> **Five minutes:** download at least 30 book covers from `https://books.toscrape.com/` (variants 1-10) or 30 sounds from `https://sound-effects.ru/` (variants 11-20) and record their paths in a CSV.

## What you get

- a folder with the files (covers or sounds), at least 30 of them;
- `annotation.csv` with two columns: absolute and relative path to each file;
- an iterator over those paths (a class with `__iter__` and `__next__`);
- a terminal command with the output folder, the annotation file and variant parameters.

## How web scraping works

Two steps for any page: fetch the HTML with `requests.get(url)`, then parse it with `BeautifulSoup(html, "html.parser")` and find the elements you need (`find`, `find_all`).

## Theory: the minimum

### csv — writing and reading tables

```py
import csv

data = [["Name", "Age"], ["Alexey", 30]]
with open("data.csv", "w", newline="", encoding="utf-8") as file:
    csv.writer(file).writerows(data)
with open("data.csv", "a", newline="", encoding="utf-8") as file:
    csv.writer(file).writerow(["Irina", 33])
```

`newline=""` avoids blank lines between rows on Windows.

### Your own iterator

A loopable object needs two methods: `__iter__()` returns itself, `__next__()` returns the next item and raises `StopIteration` when done.

```py
class SimpleIterator:
    def __init__(self, limit):
        self.limit, self.counter = limit, 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.counter < self.limit:
            self.counter += 1
            return self.counter
        raise StopIteration

print(list(SimpleIterator(3)))   # [1, 2, 3]
```

### requests — HTTP requests

```py
import requests

response = requests.get(url, headers={"User-Agent": "Mozilla/5.0"})
if response.ok:
    html = response.text     # page text
    blob = response.content  # bytes (images, audio)
```

Use `content` for binary files, `text` for HTML.

### BeautifulSoup — parsing HTML

```py
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, "html.parser")
links = soup.find_all("a")
for link in links[:5]:
    print(link.get_text(strip=True), link.get("href"))
```

`soup.find("img", class_="thumbnail")["src"]` gives a relative URL — join it with the page URL using `urljoin`.

## Task

1. Download at least 30 files of your variant.
2. Store them in one folder.
3. Create `annotation.csv` with `Absolute Path, Relative Path` columns.
4. Write an iterator class: the constructor takes the CSV path or a folder path.
5. Pass variant parameters, the folder and the annotation file via command-line arguments.

## Style rules

1. PEP8. 2. Functions/classes, one job per function. 3. Type hints and docstrings. 4. Separate modules. 5. Entry point under `if __name__ == "__main__":`. 6. Exception handling.

Details with examples: [lab_guide.md](lab_guide.md).

## Variants

Covers (1-10) from `https://books.toscrape.com/`.

| # | Task |
|---|---|
| 1 | One cover per genre; the user sets how many per genre. |
| 2 | User picks genres; equal count per genre. |
| 3 | Random genres; the user sets how many genres. |
| 4 | User picks genres to exclude; random genres except those. |
| 5 | Minimum price; covers above it. |
| 6 | The most expensive books; the user sets the count. |
| 7 | A given rating; covers with that rating. |
| 8 | Minimum rating; covers not below it. |
| 9 | Keywords in the title (one or more); covers with at least one. |
| 10 | Minimum stock count; covers not below it. |

Sounds (11-20) from `https://sound-effects.ru/`.

| # | Task |
|---|---|
| 11 | User picks categories; equal count per category. |
| 12 | Random categories; the user sets the count. |
| 13 | User picks categories to exclude; random except those. |
| 14 | Minimum and maximum duration; sounds in that range. |
| 15 | Minimum and maximum file size; sounds in that range. |
| 16 | Highest rating in the category; categories and count per category from the user. |
| 17 | Lowest download count in the category (one sound per category); the user sets how many categories. |
| 18 | Highest rating on the site; the user sets the count. |
| 19 | Keywords in the title; sounds with at least one. |
| 20 | Random sounds from the site; the user sets the count. |

## How to check it works

- `ls` the folder: at least 30 files (as the variant requires).
- `head annotation.csv`: header plus two columns, and the paths exist.
- `len(list(iterator))` equals the number of rows in the CSV.

## Useful links

- [csv (doc)](https://docs.python.org/3/library/csv.html)
- [Creating iterators](https://www.pythonforbeginners.com/basics/how-to-create-an-iterator-in-python)
- [requests (doc)](https://requests.readthedocs.io/en/latest/)
- [BeautifulSoup (doc)](https://beautiful-soup-4.readthedocs.io/en/latest/)
