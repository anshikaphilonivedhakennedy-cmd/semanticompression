# Semantic Compression with BART

This project explores **semantic compression** of text — using a pretrained
language model (BART) to compress passages while preserving meaning, then
evaluating the trade-off between compression ratio and reconstruction quality.

Unlike classical compression (which works on bytes), semantic compression
operates on *meaning*: the goal is to produce a shorter representation that
can be expanded back into text conveying the same ideas, even if the wording
differs from the original.

## Project files

- `SemanticCompression_VersionB.ipynb` — main Jupyter notebook containing the
  experiments, model setup, compression/reconstruction pipeline, and
  evaluation metrics.
- `SemanticCompression_VersionB_Anshika_Kennedy_report.docx` — written
  report with methodology, results, and analysis.

## How to run

1. Clone this repository or download it as a ZIP.
   ```bash
   git clone https://github.com/anshikaphilonivedhakennedy-cmd/semantic-compression.git
   cd semantic-compression
   ```
2. Open `SemanticCompression_VersionB.ipynb` in Jupyter Notebook, JupyterLab,
   or upload it to [Google Colab](https://colab.research.google.com/) for a
   zero-install experience.
3. Run the first cell to install the required packages.
4. Run the remaining cells from top to bottom.

## Requirements

- Python 3.9+
- `transformers`
- `torch`
- `numpy`
- `pandas`
- `matplotlib`

If you are running locally, you can install everything in one line:

```bash
pip install transformers torch numpy pandas matplotlib
```

A GPU is recommended for faster inference but not required.

## Method overview

1. **Encode** — input text is passed through the BART encoder to produce a
   compact latent representation.
2. **Compress** — the latent representation is quantised / truncated to
   reduce its size.
3. **Decode** — the BART decoder reconstructs text from the compressed
   representation.
4. **Evaluate** — reconstruction quality is measured against the original
   text using semantic-similarity metrics, and compression ratio is reported
   alongside it.

## Results

See `SemanticCompression_VersionB_Anshika_Kennedy_report.docx` for the full
write-up, including plots of the quality-vs-ratio trade-off and discussion
of where semantic compression succeeds and where it breaks down.

## Author

**Anshika Kennedy**
GitHub: [@anshikaphilonivedhakennedy-cmd](https://github.com/anshikaphilonivedhakennedy-cmd)
