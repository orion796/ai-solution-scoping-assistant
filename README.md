# AI Solution Scoping Assistant

This repo contains a small web app that turns a plain-language business problem into a short AI scoping document:

- Business problem in one sentence
- Which kind of AI solution fits (and why)
- What data it needs
- The top three risks
- Three next steps

I designed the rules and the output format, wrote the test cases and ran the tests. The code was written with Claude.

## Rules I set

- Five sections, in a fixed order, 2 to 4 sentences each
- No vendor or product recommendations
- No solutions beyond what the client described
- One clarifying question if the problem is unclear
- If the problem is really about people, process or ownership, it says so before suggesting any AI

## Limits

- 1,500 characters per problem
- 6 runs per visitor, with a short wait between runs
- 100 runs a day for the whole app, to stay inside the free Gemini limits

Do not enter confidential client data. On the free tier, Google may use prompts to improve its products.

## Run it

1. `pip install -r requirements.txt`
2. Add `GEMINI_API_KEY` to `.streamlit/secrets.toml`
3. `streamlit run app.py`

The app is written to answer one real question: is this problem ready for AI, and what should happen first?
