# LysoCap-UG

Literature mining and ranking pipeline for bacteriophage endolysins active against *Klebsiella pneumoniae*.

This repository contains:

- `miner.ipynb` – Colab notebook that searches PubMed, extracts structured data from abstracts with Gemini, validates records, and ranks candidate endolysins.
- `endolysin_papers_200.csv` – the set of 200 PubMed records used for extraction.
- `ranked_direct.csv` – ranked list of endolysin candidates with **Direct** experimental evidence against *K. pneumoniae*.

## How to run

1. Open `miner.ipynb` in Google Colab.
2. Add your API keys as Colab secrets (`NCBI_API_KEY` / `GOOGLE_API_KEY` or `GEMINI_API_KEY`).
3. Mount Google Drive (or adjust the `BASE` path) so the notebook can read/write the CSVs.
4. Run the cells top-to-bottom. The notebook resumes from progress files if interrupted.

No API keys are stored in this repository.
