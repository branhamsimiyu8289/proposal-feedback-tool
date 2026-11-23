# Proposal Feedback Tool

A command-line tool that reviews freelance proposals with Google Gemini and
returns one strength, one actionable improvement, and a more compelling rewrite
of the opening sentence. The rewrite is designed to preserve your original
claims; review all suggestions before using them.

**Author:** [Branham Simiyu](https://github.com/branhamsimiyu8289)

## Requirements

- Python 3.10+
- A [Gemini API key](https://aistudio.google.com/apikey)
- An internet connection

## Setup

From this directory, create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install google-genai python-dotenv httpx
```

On macOS or Linux, use:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install google-genai python-dotenv httpx
```

Set `GEMINI_API_KEY` in your environment, or create a `.env` file:

```env
GEMINI_API_KEY=your_api_key_here
```

The `.env` file is excluded from Git. Keep your API key private.

## Use

Run without arguments to paste a multi-line proposal. Enter `END` on its own
line to submit:

```powershell
.\.venv\Scripts\python.exe .\main.py
```

Or pass proposal text as a quoted argument:

```powershell
.\.venv\Scripts\python.exe .\main.py "I can build your booking website using Python and React."
```

The tool prints a strength, weakness, and rewritten opening sentence. Use
`.venv/bin/python main.py` for either command on macOS or Linux.

## Privacy

Proposal text is sent to Google's Gemini API for review. Avoid including
confidential client details or other sensitive information. AI feedback can be
inaccurate; verify it before use.
