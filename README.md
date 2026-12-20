# flashcard

## TL;DR
A Tkinter flashcard app for learning Russian vocabulary. Each card shows a Russian word, then flips to the English meaning after 4 seconds.

## What
The app picks a random card and shows the Russian word on the front. After 4 seconds the card flips to show the English translation.
- ✓ (I know it): removes the word from the current session and saves the remaining words to `data/words_to_learn.csv`.
- ✗ (I don't know it): moves on to the next random card.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise Tkinter GUIs, pandas and saving progress to a file.

## How

### Data
- `data/Russian English - Sheet1.csv`: columns `Russian, English`, 1,022 word pairs (counted from the file). This is the deck the app loads.
- `data/words_to_learn.csv`: written by the app as you mark words as known.
- `data/french_words.csv`: a French–English list with 101 rows. The current code doesn't use it.
- Source: the word lists were provided in Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp* course.

### Approach
- Load the deck with pandas, as a list of `{Russian, English}` dicts.
- `new_card()` picks a random word, shows the front image and schedules `reverse()` after 4,000 ms with `root.after`.
- `save()` removes the current word, writes the remaining list to `words_to_learn.csv` and shows the next card.

### Tech stack
Python, Tkinter, pandas.

## Results
No metrics. This is an interactive app. The committed `data/words_to_learn.csv` has 1,001 rows.

<img src="screenshots/app.png" alt="Flashcard showing a Russian word" width="450">

Note: on startup the app always loads the full `Russian English - Sheet1.csv` (both branches of the `try/except` read the same file), so progress saved in `words_to_learn.csv` isn't picked up again on the next launch.

## How to run
There is no requirements file in the repo. These dependencies come from the imports:

```bash
pip install pandas
python main.py   # run from the repo root so data/ and images/ are found
```

## Links
- Repo: https://github.com/AchintyaShah25/flashcard
