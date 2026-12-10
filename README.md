# Govt Job Notification Assistant (RAG)

An AI tool that reads an **official** government job notification and gives aspirants trustworthy answers, a syllabus checklist and a study plan, with every fact traceable to the official document.

## The problem
When a government job notification is released, aspirants find many websites with wrong, copied or made-up details, while the official website often crashes under heavy traffic. Aspirants waste time and can miss or mis-read important details such as dates, eligibility and fees.

## The idea
Use only the **official notification PDF** as the source, and show where every answer comes from. Nothing is shown without a source.

## What it does (prototype)
Tested on the APPSC Group-I notification No. 07/2026.

| Notebook | What it does |
|---|---|
| `Step1_Extract_Notification.ipynb` | Extracts key details (dates, vacancies, posts, fee, exam stages) into structured JSON, then checks each value against the PDF text and flags what it cannot find. |
| `Step2_Ask_Notification.ipynb` | Answers questions about the notification with RAG. Each answer cites the page numbers it came from, and says "not found" instead of guessing. |
| `Step3_Syllabus_Plan.ipynb` | Finds the syllabus in the PDF, builds a paper / section / topic checklist, checks that topics come from the document, calculates application status from dates, creates a study plan and exports a PDF. |

## How it works
1. Read the PDF and split it into chunks (page by page, with page numbers).
2. Convert chunks to embeddings and store them in a vector database (Chroma).
3. For a question, retrieve the most similar chunks (semantic search).
4. Send the chunks and the question to an LLM (Google Gemini REST API) with strict rules: answer only from the context, cite pages, say "not found" if unsure.
5. Verify extracted values against the source text before showing them.

## Tech
Python, Google Colab, Gemini API (REST), ChromaDB, pypdf, fpdf2.

## How to run
1. Open a notebook in Google Colab.
2. Get a Gemini API key from Google AI Studio and save it in Colab **Secrets** as `GEMINI_API_KEY` (turn on Notebook access). Never put the key in code.
3. Run the cells from top to bottom and upload a notification PDF when asked.

## What I learned / engineering decisions
- LLMs can invent facts, so every value is verified against the source text and unverified values are flagged for manual checking.
- PDF text extraction can miss text (for example, an exam fee amount was missing from the text layer of this PDF), so important values need a human check.
- API calls use retries with backoff and fallback models, because services return temporary errors (503/429) and model names get retired.
- Application status is computed from dates, so the tool does not promote an apply link after the deadline.

## Limitations
- Works on one notification at a time, uploaded by the user. It does not yet find notifications automatically.
- The study plan is a simple even split of topics, not adapted to difficulty.
- Mains syllabus is not covered yet.
- AI output can contain mistakes. Always verify details on the official website before applying.

## Next steps
- FastAPI backend (`/ask`, `/syllabus`) and a simple web page.
- Automatic checking of official sites for new notifications.
- More exams (for example RRB JE).
