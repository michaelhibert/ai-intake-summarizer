# AI Use-Case Intake Summarizer

A Python notebook that uses the Claude API to review AI use-case requests and turn free-text submissions into a structured intake table for an executive oversight committee (EOC).

## The problem

In an AI governance program, business teams submit AI ideas in free text. Some are clear, some are vague, and some carry real risk. Someone has to read each one, summarize it, check for missing information and risk, and recommend a decision. That review is slow and inconsistent when done by hand.

## How it works

1. **Submissions:** a list of free-text AI requests (three test cases: clear, vague and high-risk).
2. **System prompt:** Claude acts as a portfolio manager reviewing requests for the EOC. It must return only JSON with five fixed fields: summary, value, risks, missing information and recommendation. It must flag decisions about people made without human review, use "Not provided" for missing information, and never invent figures.
3. **Parsing:** Python's `json` library converts each reply into a dictionary.
4. **Table:** pandas combines the reviews into a DataFrame and saves it as `intake_reviews.csv`.
5. **Summary:** a count of recommendations and a list of requests not ready to proceed.

## Results

| Submission | Recommendation |
| --- | --- |
| Finance: flag duplicate vendor invoices (3 years of SAP data, 200 hours/year saved) | Pilot |
| Marketing: "use AI for stuff" | Needs more information |
| HR: rank candidates and auto-reject the bottom half without review | Decline |

## What I learned

- Vague instructions ("be concise") give inconsistent output. Fixed sections, limits and a fixed set of decision values give output that code can rely on.
- Text written for people isn't reliable input for code. Asking for JSON made each field, especially the recommendation, usable for sorting and counting.
- A notebook can appear to work because of variables left in memory. Restarting and running all cells is the real test.

## Limitations and next steps

- Tested on three sample submissions. A real deployment would need a larger test set and a way to measure review quality.
- Model output can vary between runs, and there's no error handling yet if a reply isn't valid JSON.
- Any legal or regulatory point in a review should be verified by a person before it reaches a decision-maker.
- Next: an intake agent that uses tool calls to ask follow-up questions and log requests automatically.

## Setup

- Built in Google Colab with the `anthropic` and `pandas` libraries, using the `claude-haiku-5-5` model.
- The API key is stored in Colab Secrets as `ANTHROPIC_API_KEY` and is never written in the notebook.
