# 🧬 Biotech Study Assistant

A Generative AI app that helps students study from their own notes. Upload a PDF or TXT file, ask questions, get summaries or take a quiz.

**Live app:** PASTE-YOUR-APP-LINK-HERE

## Features
- **LLM API:** Google Gemini (gemini-3.5-flash-lite)
- **Prompt engineering:** instructions make the AI act as a simple, friendly biotech tutor
- **RAG:** notes are split into chunks, and the most relevant ones are retrieved with TF-IDF
- **Tools:** `search_notes` and `overview`
- **Agent:** the model decides which tool to call

## Architecture
```mermaid
flowchart TD
    A[Student] --> B[Streamlit web app]
    B --> C[Extract text and split into chunks]
    B --> D[Gemini agent with tutor prompt]
    D -->|question| E[search_notes tool]
    D -->|summary or quiz| F[overview tool]
    E --> C
    F --> C
    D --> B
```

## How to run
1. `pip install -r requirements.txt`
2. Add `GEMINI_API_KEY = "your-key"` to `.streamlit/secrets.toml` (never upload this file)
3. `streamlit run app.py`

## Limitations
- Scanned or photo PDFs are not supported.
- AI answers can be wrong, so check them against your textbook.
