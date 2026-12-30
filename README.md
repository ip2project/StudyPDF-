# StudyPDF – AI-Powered E-Learning Platform
PDF → Summary → Quiz → Doubt Solving → Progress

## Run it
```bash
pip install -r requirements.txt
python app.py            # open http://localhost:5000
```
- **Admin login:** `admin@studypdf.local` / `admin123` (change via `.env.example` variables `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `SECRET_KEY`).
- **Students:** click “I’m a student” → Create account.
- Optional: `export ANTHROPIC_API_KEY=...` for LLM-written chat answers and summaries. Without it, a built-in extractive engine is used.

## How it maps to the presentation
| Slide | Where |
|---|---|
| Setup, Student/Admin login | `static/app.js` (setup, login), `/api/login`, `/api/signup` |
| Student dashboard | `V.dash` |
| Admin dashboard (users, PDFs, quizzes, sessions) | `V.admin`, `/api/admin/*` |
| PDF upload & processing: Extract → Chunk → Index → AI | `/api/upload` → `ai.extract`, `ai.chunk`, `ai.build_index` |
| AI summary | `ai.summarize`, `/api/docs/<id>/summary` |
| Auto quiz: MCQ, True/False, Short Q&A | `ai.make_quiz`, `/api/docs/<id>/quiz`, `/grade-short` |
| Chat-with-PDF (RAG) | `ai.search` (vector search) → `ai.answer`, `/api/docs/<id>/chat` |
| Progress dashboard | `/api/attempts`, `/api/progress` |

## Architecture
Frontend (`static/`) → Flask REST API (`app.py`) → NLP/LLM services (`ai.py`) → vector index (TF-IDF, `data/index/*.pkl`) + SQL database (`schema.sql`, SQLite) → dashboards.

## Notes and next steps
- **Database:** SQLite by default (zero setup). `schema.sql` is plain SQL; for MySQL change `INTEGER PRIMARY KEY AUTOINCREMENT` to `INT AUTO_INCREMENT PRIMARY KEY` and swap `sqlite3` for `PyMySQL`/SQLAlchemy in `app.py`.
- **Vector DB:** TF-IDF similarity works offline. To use neural embeddings, replace `build_index` / `search` in `ai.py` with sentence-transformers + FAISS or Chroma; nothing else changes.
- **Quiz quality:** questions are generated from the PDF’s own sentences (fill-in-the-blank MCQs, true/false with swapped terms). With an API key you can route `make_quiz` through the LLM for richer questions.
- **Scanned PDFs** need OCR first (the upload returns a clear error).
- For production: set a strong `SECRET_KEY`, run behind gunicorn, and serve over HTTPS.
