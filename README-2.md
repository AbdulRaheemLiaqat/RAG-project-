# Assignment 4 — RAG Solution

This project implements Retrieval-Augmented Generation for the supplied scanned handwritten AI assignment PDF.

## Files

- `RAG_Assignment_4_Solution.ipynb` — complete notebook
- `requirements.txt` — Python dependencies
- `README.md` — setup and explanation

## Pipeline

PDF → OCR → chunking → embeddings → FAISS vector search → retrieved context → Gemini → grounded answer

## Run

### Option A: Google Colab

1. Open `RAG_Assignment_4_Solution.ipynb` in Colab.
2. Run the installation cell.
3. Upload `Ai Ass 4.pdf` when prompted.
4. Enter your Gemini API key when prompted.
5. Run all cells.
6. The notebook asks five document-specific questions and performs a hallucination test.

### Option B: Jupyter/Anaconda

Put `Ai Ass 4.pdf` in the same folder as the notebook.

Install dependencies:

```bash
pip install -r requirements.txt
```

Make sure Tesseract OCR is installed and available on your PATH.

Then open the notebook in Jupyter Notebook or JupyterLab and run all cells.

## API key safety

The notebook does **not** contain a real API key.

It reads `GOOGLE_API_KEY` from the environment or asks for it using `getpass`. Never commit a real API key to GitHub.

## Expected source checks

The handwritten document shows these results:

- Q1(a): `0.0288`
- Q1(b): `0.002`
- Q1(c): `0.08`
- Q2 final learned weights: `(0, 0, 1)`
- Q3 hidden outputs: approximately `0.6273`, `0.6285`
- Q3 output predictions: approximately `0.7314`, `0.7412`

Because the PDF is handwritten, OCR may occasionally misread mathematical symbols. Always compare retrieved chunks with the original page when a result looks suspicious.
