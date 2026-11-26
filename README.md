# AI Resume Matcher

Ranks resumes against a job description using a hybrid of semantic similarity and skill coverage.

**Live demo:** coming soon

<!-- ![App screenshot](screenshot.png) -->

## What it does
- Paste a job description and upload resumes (PDF or TXT)
- Get a ranked list with a final score, a semantic score and a keyword score
- See matched and missing skills per resume, and download the ranking as CSV

## How it works
1. Extract text from each resume (pdfplumber)
2. Split the resume into sentence-sized chunks
3. Embed the job description and the chunks with all-MiniLM-L6-v2 and compute cosine similarity
4. Semantic score = average of the top 3 most relevant chunks
5. Extract skills from a curated list with regex; keyword score = share of the JD's skills the resume covers
6. Final score = 0.7 x semantic + 0.3 x keyword

## Design decisions
- **Hybrid scoring:** embeddings handle synonyms but can blur exact terms; keywords are exact but miss meaning.
- **Chunking:** the model reads about 256 tokens, so a whole resume would be truncated.
- **Top 3 chunks:** stops irrelevant sections from diluting a strong match.
- **Curated skills list:** clean, explainable output (trade-off: it needs manual upkeep).

## Tech stack
Python, Streamlit, sentence-transformers, NumPy, pandas, pdfplumber, pytest

## Run locally
    git clone https://github.com/cherizone/resume-matcher.git
    cd resume-matcher
    python3 -m venv venv
    source venv/bin/activate
    python -m pip install -r requirements.txt
    python -m streamlit run app.py

## Tests
    python -m pytest -v

## Limitations
- The 0.7 / 0.3 weights are a judgment call, not tuned on labeled data
- Scanned (image-only) PDFs have no text layer and are not supported
- The skills list is manual; short words like go, c and excel can false-match
- The job description is embedded as one block, so very long ones are truncated

## Next steps
Tune the weights on a labeled set, chunk the JD too, add OCR, add LLM-written feedback.

## Credits
Hybrid-scoring idea inspired by elfacu0/resume-matching. Reimplemented from scratch as a lightweight Streamlit app.
