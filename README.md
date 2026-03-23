# AI Text Summarizer & Insight Extractor

A modern, glassmorphic research assistant that summarizes PDF papers and extracts deep insights using Gemini and OpenAI APIs.

## ✨ Features
- **PDF Upload**: Upload research papers for analysis.
- **Raw Text Processing**: Paste notes or excerpts directly.
- **Executive Summaries**: Generate high-quality abstracts and methodology overviews.
- **Deep Insights**: Ask specific questions about the document.
- **Multi-format Export**: Export results to TXT, Word (DOCX), or PDF.
- **History Tracking**: Keep track of your uploaded documents.

## 🚀 Getting Started

### 1. Setup Environment
Clone the repository and install dependencies:
```bash
pip install -r requirements.txt
```

### 2. Configure API Keys
Copy `.env.example` to `.env` and add your Gemini API key:
- `GEMINI_API_KEY`: Get it from [Google AI Studio](https://aistudio.google.com/)

```env
GEMINI_API_KEY=your_key_here
```

### 3. Run the App
```bash
uvicorn app:app --reload
```
Open `http://localhost:8000` in your browser.

## 🛠 Tech Stack
- **Backend**: FastAPI, SQLAlchemy (SQLite), FAISS (Vector DB)
- **AI**: Google Gemini 1.5 Flash (Summarization & Embeddings)
- **Frontend**: HTML5, Vanilla CSS (Glassmorphism), JavaScript
- **Processing**: PyMuPDF, python-docx, FPDF

## 📝 License
MIT
