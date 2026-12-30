:::writing{variant="standard" id="73192"}
# NameLM

A hands-on learning repository following **Andrej Karpathy's [Zero to Hero / makemore](https://github.com/karpathy/makemore)** series.

I'm working through the videos one by one, typing out the code myself and writing explanations/notes as I learn. The goal is to understand how language models work by building them step by step, starting with simple character-level models.

> This is a personal learning project inspired by Karpathy's teaching material. It is not the official `makemore` repository.

## Progress

- [x] **Part 1 — Bigram Language Model**
  - Character-level tokenisation
  - Building a bigram model from character counts
  - Sampling names from the learned probability distribution
  - Evaluating the model with a loss function

- [x] **Part 2 — MLP Language Model**
  - Building a neural language model with an MLP
  - Using embeddings to represent characters
  - Preparing context windows for training
  - Training the model with PyTorch

- [x] **Part 3 — Activations & Gradients**
  - Understanding forward and backward propagation
  - Visualizing activations and gradients
  - Understanding vanishing and exploding gradients
  - Weight initialization and Batch Normalization

- [x] **Part 5 — Building a WaveNet**
  - Building a deeper character-level language model
  - Understanding hierarchical context aggregation
  - Implementing dilated causal convolutions
  - Expanding the context window through convolutional layers
  - Training and generating names using a WaveNet-style architecture

*The checklist reflects my progress and will be updated as I work through the series.*

## Repository Structure

```text
NameLM/
├── notebooks/
│   ├── 01_bigram.ipynb
│   ├── 02_mlp.ipynb
│   ├── 03_activations_gradients.ipynb
│   └── 05_wavenet.ipynb
├── data/
│   └── names.txt
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Open the notebooks

```bash
jupyter notebook
```

Open the notebooks in the `notebooks/` folder and run the cells in order.

## Requirements

- Python 3.10 or newer
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook

See [`requirements.txt`](requirements.txt) for the Python packages.

## Credits & References

- **Andrej Karpathy** — [makemore repository](https://github.com/karpathy/makemore)
- **Neural Networks: Zero to Hero** — [YouTube lecture series](https://www.youtube.com/@AndrejKarpathy)

All credit for the original teaching material and explanations goes to Andrej Karpathy. This repository is for learning and experimentation.
:::Note: I kept Part 4 out entirely rather than marking it incomplete. Also, verify the notebook filenames against your actual repository before pushing.