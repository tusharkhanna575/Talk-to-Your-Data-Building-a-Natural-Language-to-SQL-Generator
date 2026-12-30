# Ask a database in plain English, safely

Turns questions into SQL on a company database I designed. The focus is on stopping bad SQL before it runs, and on measuring how often the answer is right.

![One question, three valid queries, three different averages](assets/result.png)

## Results

- The guard blocks all 6 attacks tried and allows all 3 harmless queries
- The rule-based engine answers 58% of 24 questions correctly, but gives 5 confident wrong answers
- A "careful" version cut wrong answers on 10 new questions from 5 to 0, by refusing instead

## What is inside

- SQL parsed with sqlglot, allow-listed and read-only
- Prompt built from schema, real values and similar examples
- Repair loop for database errors
- Scoring by the rows returned, not by SQL text

## Run it

```bash
git clone https://github.com/tusharkhanna575/Talk-to-Your-Data-Building-a-Natural-Language-to-SQL-Generator.git
cd Talk-to-Your-Data-Building-a-Natural-Language-to-SQL-Generator
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Set `GEMINI_API_KEY` as an environment variable to use Gemini. Without it, the notebook runs offline on a rule-based fallback. **The saved results come from the offline run.**

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

A generated five-table employee database. All people and salaries are invented.

## Limits

34 test questions, all written by me.

---

Day 15 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
