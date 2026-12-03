# Email List Combiner & Deduplicator

A Python script that combines Excel files with different column names into one clean, deduplicated CSV of email addresses. I built it for the common case of merging lead lists exported from different tools or teams.

**[Open in Colab →](https://colab.research.google.com/github/quinn-dolan/portfolio/blob/main/assets/docs/combine_large_email_lists.ipynb)**

![Colab Notebook Screenshot](colab-notebook-screenshot.png)

## What it does

1. **Finds the email column in each file.** The script reads only the header row (`nrows=0`) to see what each file calls its email column, such as `email` or `email_address`. No data gets loaded at this step, which saves time and memory on large files.
2. **Loads only that column.** It pulls the email column from each file, gives it a standard name, and drops blanks and duplicates within the file.
3. **Combines and dedupes.** It stacks everything into one DataFrame, runs a final dedupe to catch emails that appear in more than one file, and writes a single CSV.

## Why it's built this way

A plain `pandas.concat()` works fine on small, matching files. This script is meant for the messier version of the job:

- It never loads a full sheet when it only needs one column, so large files don't slow it down or run out of memory.
- It handles files with different schemas. When column names don't match, a basic merge can quietly drop rows, and you often won't notice until later.

## Tools

Python, pandas.
