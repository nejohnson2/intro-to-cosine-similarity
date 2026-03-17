# Intro to Cosine Similarity

A workshop notebook that builds cosine similarity from first principles — starting with dot products and vector norms, developing geometric intuition through visualizations, and applying it to language comparison using both sparse and dense representations.

## Topics Covered

1. **Foundations** — Dot products, vector norms, and the geometric connection
2. **The Cosine Similarity Formula** — Derivation, properties, and magnitude invariance
3. **Geometric Intuition** — 2D visualizations of angle, projection, and the unit circle
4. **Sparse Representations** — Bag-of-Words and TF-IDF for text comparison
5. **Dense Representations** — Sentence embeddings with `all-MiniLM-L6-v2`
6. **Comparative Analysis** — Side-by-side sparse vs. dense on the same sentences
7. **Edge Cases** — Curse of dimensionality, negation problem, cosine vs. Euclidean distance

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
jupyter notebook cosine_similarity_workshop.ipynb
```

The notebook runs end-to-end. The sentence-transformer model (`all-MiniLM-L6-v2`) will be downloaded automatically on first run (~80MB).

## Requirements

- Python 3.11+
- See [requirements.txt](requirements.txt) for dependencies
