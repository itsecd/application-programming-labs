# Lab Work No. 1. Regular Expressions

> **Two minutes:** read `data.txt` (a list of records), pick the rows matching a pattern — a regular expression — and print them (or save them to a file).

## What you get

- a program run from the terminal;
- the number of matching records and/or the records themselves on screen;
- when the variant requires it — a new file with the matching records.

## The `data.txt` file

A list of records. One record has 6 fields: surname, name, gender, date of birth, phone or email, city.

| Field | Allowed |
|---|---|
| Surname, name | start with a capital letter |
| Gender | `M`, `m`, `Male`, `male`, `F`, `f`, `Female`, `female` |
| Date of birth | `01/01/2000`, `01-01-2000`, `01.01.2000`, `1/1/2000`, `1-1-2000`, `1.1.2000`; day and month must exist, year 1900..current |
| Phone | 11 digits, starts with `8` or `+7`; e.g. `8 (012) 345-67-89`, `80123456789`, `8 012 345-67-89` |
| Email | domain `gmail.com`, `mail.ru`, `yandex.ru`; local part — letters, digits and `. _ % + -`, up to 64 chars |
| City | `Moscow` or `Moscow, ` style variants listed in the assignment |

## Theory: the minimum

### Reading a file

```py
with open("my_file.txt", "r", encoding="utf-8") as file:
    text = file.read()
```

`with` closes the file for you — no separate `close()`.
Methods: `readline()` — one line, `read()` — everything, `readlines()` — list of lines.

### Command-line arguments

```py
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("name", type=str, help="your name")
parser.add_argument("-s", "--surname", type=str, help="your surname")
args = parser.parse_args()

print(f"Hello, {args.name} {args.surname}!" if args.surname else f"Hello, {args.name}!")
```

Run: `python lab1.py Ivan -s Ivanov`.
Positional arguments (`name`) are required; named ones (`--surname`, `-s`) are optional.

### Regular expressions and the `re` library

A pattern is just a string; `r"\d+"` means one or more digits.
Symbols: `.` any char but newline, `\d` digit, `\s` whitespace, `\w` letter/digit/`_`, `[..]` one of these chars or a range `a-b`, `[^..]` anything but the listed ones.
Repetition: `{n}`, `{m,n}`, `{m,}`, `{,n}`, `?` (0 or 1), `*` (0 or more), `+` (1 or more).

| Function | What it does |
|---|---|
| `re.search(pattern, string)` | first match |
| `re.fullmatch(pattern, string)` | whole string matches |
| `re.findall(pattern, string)` | all non-overlapping matches, list of strings |
| `re.finditer(pattern, string)` | the same, one `Match` object at a time |
| `re.split(pattern, string, maxsplit=0)` | like `str.split()`, but the separator is a pattern |
| `re.sub(pattern, repl, string, count=0)` | replaces all matches |

```py
import re

text = "Numbers: 123, 456, 789 and 123"
print(re.findall(r"\d+", text))          # ['123', '456', '789', '123']
print(re.split(r"[;,.!\s]+", "one, two; three"))
```

## Task

1. Open `data.txt` and read it.
2. Write the regex that finds the records required by your variant.
3. Print the number of matches and/or the records.
4. When the variant requires it, save the matching records to a new file.

## Style rules

1. PEP8. 2. Code in functions/classes, one job per function. 3. Type hints and docstrings. 4. Separate modules. 5. Entry point under `if __name__ == "__main__":`. 6. Exception handling.

Details with examples: [lab_guide.md](lab_guide.md).

## Variants

| # | Task |
|---|---|
| 1 | Count male records. Print the count and save the records to a new file. |
| 2 | Count people born in the 21st century. Print the count and save them. |
| 3 | Count people aged 30-40. Print the count and save them. |
| 4 | Find the oldest and the youngest. Print their ages and records. |
| 5 | Find all `Ivanov(a)`. Print the count and save them. |
| 6 | Find all surnames ending in `ov(a)`. Print the count and save them. |
| 7 | Find all records with city code `927`. Print the count and save them. |
| 8 | Find all records for Moscow. Print the count and save them. |
| 9 | Find the most common first name. Print the name and its count. |
| 10 | Find all female names starting with `A`. Print the count and save them. |
| 11 | The name is given as a command-line argument. Count matching people, print the count, save them. |
| 12 | Find the most frequent phone operator code. Print the code and its count. |
| 13 | Find records with a valid phone number. Print the count and save them. |
| 14 | Find records with a valid email. Print the count and save them. |
| 15 | Check that phone numbers are unique. Print records with duplicates. |

## How to check it works

- Compare your count on `data.txt` with a manual count — they must match.
- If a file is written, open it: same fields as in `data.txt`.
- On a missing path, print a clear error instead of a traceback.

## Useful links

- [Reading and writing files (doc)](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [argparse (doc)](https://docs.python.org/3/library/argparse.html)
- [re (doc)](https://docs.python.org/3/library/re.html)
