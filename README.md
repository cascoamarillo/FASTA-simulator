# FASTA Search Simulator

An interactive teaching tool for Lab 03 (FASTA and BLAST - Bioinformatics Algorithms BIOL-530/630). It shows how search parameters change protein FASTA results.

## Files

- `index.html`: a one-screen web app. Open it in any browser, or serve it with GitHub Pages.
- `Lab03_FASTA_search_simulator.ipynb`: a matching Jupyter notebook that also runs in Google Colab.

## What students can change

- **Query:** human EF-1α (P68104.1), human HSP70 (NP_006588.1), E. coli EF-Tu (NP_417798.1), yeast MDF1 (NP_009873.1, an orphan protein) and human MED15 (NP_001003891.1, a low-complexity protein).
- **Database:** single-species proteomes, from E. coli up to the full UniProtKB.
- **Scoring matrix:** BLOSUM50, 62 or 80.
- **ktup:** 1 or 2.
- **Low-complexity filter:** on or off.

## Output

- A score histogram of observed vs expected counts, with normalized similarity score on the x axis and number of library sequences, on a log scale, on the y axis.
- A hit list with E-values, % identity, overlap and short descriptions of known homologs.
- The scan time, and a results log that can be copied.
- Guided experiments, plus an instructor view that marks the real homologs.

## Notes

- Database sizes, scores and hits are **simulated estimates**, not results from real searches. Check one or two runs against the UVA FASTA server.
- Hosting: GitHub Pages, deployed from the `main` branch at `/ (root)`.

Created December 2026.
