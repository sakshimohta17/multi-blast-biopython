# Multi-BLAST: Run 5 BLAST Searches from One FASTA File

**TechMedBuddy biomedical data analysis training project (April–May 2025) · Sakshi Mohta**

This Google Colab notebook takes a DNA sequence from a FASTA file and runs **5 types of BLAST search** against NCBI's databases in one pass. It uses Biopython, then collects the top hits from every search into one table and exports it as a CSV.

**Why:** finding out what an unknown sequence is often means running several BLAST searches by hand on the NCBI website, one search type at a time. This notebook runs all 5 from a single upload and puts the results side by side.

---

## What it does

1. **Upload** a FASTA file. The notebook reads the first sequence in it.
2. **Translate** the DNA to protein for the protein-query searches.
3. **Run** 5 BLAST searches through NCBI's web service with a reusable `run_blast()` function. You can set the E-value cutoff, number of hits, organism filter, word size, scoring matrix and gap costs.
4. **Summarize** the best-scoring match for each hit in a pandas table, show the top 5 hits per search, and download everything as `blast_results.csv`.

| Search | Query | Database | What it answers |
|---|---|---|---|
| **blastn** | DNA | nt (nucleotide) | Which known genes or genomes match this DNA? |
| **blastx** | DNA, translated in 6 frames | nr (protein) | What protein could this DNA encode? |
| **blastp** | Protein | nr (protein) | Which known proteins is it similar to? |
| **tblastn** | Protein | nt, translated in 6 frames | Where might this protein be encoded in other genomes? |
| **tblastx** | DNA, translated in 6 frames | nt, translated in 6 frames | Are there distant protein-level matches between DNA sequences? |

### Output

`blast_results.csv` has one row per hit:

| Column | Meaning |
|---|---|
| `program` | Which BLAST search found the hit |
| `hit` | Description of the matching database record (first 100 characters) |
| `accession` | NCBI accession number |
| `length` | Length of the matching sequence |
| `e_value` | Expected number of chance matches (lower is better) |
| `score` | Alignment score of the best-scoring segment |
| `identity_%` | Percent identical positions in that segment |

<!-- Add a screenshot of your results table here -->
![Example results table](images/example_output.png)

## How to run

1. Open `BLAST_py.ipynb` in Google Colab.
2. Run the setup cell. It installs Biopython:
   ```bash
   pip install biopython
   ```
3. Upload a FASTA file when prompted. A short test sequence is in `examples/sample.fasta`.
4. Run the remaining cells. Each search runs on NCBI's servers and can take several minutes.

## Tips and limitations

- **Use short sequences** (a single gene or coding region, roughly under 5,000 bp). Web BLAST is slow for long sequences, and tblastx on a long query against nt can take a very long time or time out.
- **Protein query:** the notebook translates reading frame 1 up to the first stop codon. That works for a coding sequence that starts at its start codon. For genomic DNA it can give a very short protein, so upload a coding sequence or use the longest open reading frame instead.
- **One hit, one segment:** the table keeps only the best-scoring segment for each hit.
- NCBI asks users not to send many web BLAST requests at once, so run searches one at a time.

## Repository structure

```
TechMedBuddy/
├── BLAST_py.ipynb        # main Colab notebook
├── examples/
│   └── sample.fasta      # short test sequence
├── images/
│   └── example_output.png
├── requirements.txt
└── README.md
```

## Tools

Python · Biopython (`Bio.SeqIO`, `Bio.Seq`, `Bio.Blast.NCBIWWW`, `Bio.Blast.NCBIXML`) · pandas · NCBI BLAST · Google Colab

## Possible next steps

- Find the longest open reading frame automatically for the protein searches
- Filter hits by E-value and percent identity
- Support FASTA files with multiple sequences
