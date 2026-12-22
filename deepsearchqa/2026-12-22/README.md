# DeepSearchQA, December 22, 2026

[DeepSearchQA](https://huggingface.co/datasets/google/deepsearchqa) is a public benchmark by Google DeepMind with 900 research questions from 17 fields. Most of them need several searches and a complete list of answers. An answer is only fully correct if nothing is missing and nothing wrong was added.

## Result

| Result | Answers | Share |
| --- | --- | --- |
| **Fully correct** | **799** | **88.8%** |
| Everything found, but with extra items | 43 | 4.8% |
| Partly correct | 27 | 3.0% |
| Wrong | 31 | 3.4% |

- **F1 score:** 94.8%
- **Typical time per answer:** 43 seconds (median)

With 900 questions, a score like this is accurate to about 2 percentage points.

## Result by field

| Field | Fully correct | Questions |
| --- | --- | --- |
| Politics & Government | 135 | 148 |
| Finance & Economics | 113 | 132 |
| Geography | 86 | 95 |
| Education | 84 | 94 |
| Health | 80 | 92 |
| Science | 79 | 90 |
| Other | 60 | 65 |
| History | 38 | 44 |
| Travel | 33 | 36 |
| Media & Entertainment | 26 | 29 |
| Arts | 23 | 26 |
| Technology | 19 | 22 |
| Sports | 17 | 20 |
| Current Events | 2 | 3 |
| Biology | 2 | 2 |
| Linguistics | 1 | 1 |
| Arts & Entertainment | 1 | 1 |

## How we tested

- We asked all 900 questions on December 22, 2026, each in a new chat and without extra hints.
- We used the settings of a paid Risphai plan. Risphai chose the model for every question itself, as it does in the app.
- Risphai couldn't ask questions back. The check that can decline certain topics was off, so that every question got an answer.
- The AI model Gemini 3.8 Flash graded the answers with the benchmark's [official grading prompt](https://www.kaggle.com/code/andrewmingwang/deepsearchqa-starter-code). We didn't change any grade.
- We blocked websites that are known to publish the solutions. This can't rule out that a solution appears somewhere else on the web.
- Three answers reached a technical time limit of our test. We repeated all three once with more time and counted the new results.

Risphai changes all the time, so a new test can give a different result.

## The results file

[results.csv](results.csv) has one row per question:

| Column | Meaning |
| --- | --- |
| `question` | Position of the question in the dataset file `DSQA-full.csv`, starting at 1 |
| `field` | Field of the question, as named in the dataset |
| `result` | `fully_correct`, `extra_items`, `partly_correct` or `wrong` |
| `f1` | F1 score of the answer, from 0 to 1 |

We don't publish the questions, solutions or answers here, so that they don't end up in search results and make the benchmark easier. You can find the questions in the [original dataset](https://huggingface.co/datasets/google/deepsearchqa).

## Source

DeepSearchQA was created by Google DeepMind and is available under the Apache 2.0 license. The method is described in the [paper](https://arxiv.org/abs/2601.20975).

Google and Gemini are trademarks of Google LLC. Risphai is independent and isn't affiliated with or endorsed by Google or Kaggle, and they haven't confirmed this result.
