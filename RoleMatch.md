[← Pranali Bable](https://github.com/pranalibable06)

# RoleMatch

**How much does a student's goal change the first recommendation?**

Consider three searches for a remote internship of up to six months. Each student lists Python and SQL. Only the goal changes.

| What the student wants | First recommendation |
| --- | --- |
| No goal supplied | Python Backend Intern |
| Improve the relevance of search results | Search & Ranking Intern |
| Move data through scheduled workflows | Data Engineering Intern |

All examples come from a catalogue of 45 fictional internships.

## From a search to a comparison

A student searches for remote Python internships paying at least ₹15,000 a month. A follow-up can narrow the duration without losing the location or pay requirement. “Only three months” returns three roles. “Up to three months” includes a fourth, shorter role.

![RoleMatch showing four remote Python internships and a comparison of two roles with different pay, duration and skill gaps.](images/rolematch-compare.png)

The student knows two of the three skills listed for each role. The data quality role pays ₹5,000 more per month. The data analyst role finishes a month earlier.

## What determines the order?

1. SQLite filters listings by the student's constraints, including location, duration and minimum stipend.
2. The ranker measures skill coverage and compares the student's goal with the listing. It combines exact word overlap with cosine similarity between word vectors derived from TF-IDF and a 24-dimensional SVD.
3. When both signals are available, goal relevance contributes 55% and skill coverage contributes 45%. The score describes the match within this catalogue.

## Where the language model helps

For a selected role, a local Qwen model requests a read-only search tool. Python applies the current filters and retrieves the listing. The model receives the task and skills for that listing, then proposes a practice question. If validation fails, the original task remains visible.

![A practice question for the Data Quality Intern role asks how to check blank IDs and incorrectly formatted dates, with a link back to the selected task.](images/rolematch-advisor.png)

## Evaluation

The same test profiles were ranked twice. Each of 26 profiles had a preferred listing, and four additional profiles were expected to return no results.

| Ranking method | Preferred role first | Preferred role in top three | Correct empty searches |
| --- | ---: | ---: | ---: |
| Skills alone | 19/26 | 23/26 | 3/4 |
| Skills and goal | **25/26** | **26/26** | **4/4** |

**One miss worth investigating.** A profile looking for work on unreliable AI answers got an AI agent role first and the intended evaluation role second. This is a useful test of whether the ranking can distinguish building an assistant from evaluating one.

These synthetic profiles overlap with topics used during development. The test measures ranking on this catalogue with filters already parsed. Real student preferences and interview outcomes would need a separate evaluation.

**Tools** · Python, SQLite, NumPy, TF-IDF, SVD, cosine similarity, Ollama, Qwen, structured JSON
