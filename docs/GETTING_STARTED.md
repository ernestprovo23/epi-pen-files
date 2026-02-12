# Getting Started

This repo is for collaborative work on the Epstein files review pipeline and UI.

## Local setup (placeholder)

```
# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## Running the UI (placeholder)

```
uvicorn src.api.main:app --host 0.0.0.0 --port 8085
```

## Data rules

- Do not commit raw PDFs, images, or large datasets.
- Do not include PII or sensitive content.
- Use tiny sample files if needed and label them clearly.
