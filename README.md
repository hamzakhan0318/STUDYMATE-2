# StudyMate

A NotebookLM-style study app built with Streamlit and Groq.

## Features
- English and Urdu (chat can answer in both at once)
- Chat: ask any question, with or without your own PDF/TXT/MD sources
- Mind map, audio overview (MP3), video overview (narrated slides, MP4)
- Interactive quiz and flashcards
- Written report with Markdown download

## Run locally (Python 3.10+)
```bash
pip install -r requirements.txt
export GROQ_API_KEY="your_key"      # Windows PowerShell: $env:GROQ_API_KEY="your_key"
streamlit run app.py
```
Get a key at https://console.groq.com/keys. You can also paste it in the sidebar.

## Deploy on Streamlit Community Cloud
Add this under the app's Secrets:
```toml
GROQ_API_KEY = "your_key"
```
Never commit your key to GitHub. If the key is in Secrets, everyone who can open
the app uses your quota. Leave it out to make each visitor enter their own.

## Limits
- Only the first 12,000 characters of your sources are used.
- Scanned PDFs are not read.
- Audio and video use gTTS (needs internet).
- Urdu text in uploaded PDFs may not extract correctly; use a TXT file.
- Urdu video needs `packages.txt` in the repository (Linux/Streamlit Cloud).
  On Windows or macOS, change `URDU_FONT` in `app.py`; raqm support is also needed.
- The model has no live web search, and answers can be wrong.
