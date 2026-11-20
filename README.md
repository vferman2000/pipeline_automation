# Follow-Up Finder

A lightweight Python tool I built to track my contact pipeline. It reads a CSV file of contacts and tells me who is due for a follow-up, so nobody waits more than 7 days to hear back from me.

## What it does

- Counts contacts in each pipeline stage: Outreach, Connected, Interview, Thanked and Champion
- Skips contacts with no stage and reports how many it skipped
- Flags possible duplicate contacts (the same first name at the same company) for me to check manually
- Lists contacts whose last touch was 7 or more days ago, with their stage and the number of days since that touch
- For contacts who aren't due for a follow-up yet, suggests a "touch by" date that skips weekends and US public holidays, using the free [Nager.Date](https://date.nager.at) holiday API

If the holiday service can't be reached, or returns an error or an unexpected response, the tool prints a short message, skips the holiday check and keeps running.

## How to run it

You need Python 3.

1. Open this repository in a GitHub Codespace.
2. In the terminal, run:

   ```bash
   python3 follow_up_finder.py
   ```

3. The tool reads `sample_contacts.csv`, a fictional sample file, and prints the results in the terminal.

## Input file

The contact file is a CSV with one row per contact and these columns:

| Column | What it holds |
|---|---|
| `first_name` | The contact's first name |
| `company` | Where they work |
| `stage` | Their pipeline stage, such as Outreach or Connected |
| `last_activity` | The date of my last touch, as `YYYY-MM-DD` |

## What it does not do

- It does not connect to a CRM or to LinkedIn.
- It only reads the CSV file and reports. It never edits the file or changes any records.

## Privacy

- All data in this repository is fictional. No real names or contact details are used.
- A `.gitignore` file keeps my `private/` folder out of Git, so nothing in it is ever committed or pushed to GitHub.
