# Bangla Text Generation with LSTM

A character-level deep learning project that trains an LSTM model to generate Bangla-style text inspired by classic literary patterns.

## Project Overview

This repository contains a Jupyter notebook:

- `A1_Assesment__incomplete_sequential_modeling_lab_v2.ipynb`

The notebook demonstrates an end-to-end sequential modeling workflow using PyTorch:

1. Data preparation from a Bangla text corpus
2. Unicode-aware character tokenization
3. Character-level sequence creation
4. LSTM model design and training
5. Temperature-based text generation

## Key Features

- Character-level language modeling for Bangla text
- Unicode-friendly preprocessing pipeline
- Multi-layer LSTM architecture with dropout regularization
- Gradient clipping for training stability
- Learning rate scheduling with cosine annealing
- Autoregressive text generation with controllable temperature

## Tech Stack

- Python 3.9+
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
.
|-- A1_Assesment__incomplete_sequential_modeling_lab_v2.ipynb
`-- README.md
```

## Environment Setup

### 1. Clone or open the project folder

```bash
cd assignment
```

### 2. Create and activate a virtual environment (recommended)

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install torch numpy matplotlib jupyter
```

## How to Run

1. Launch Jupyter:

```bash
jupyter notebook
```

2. Open `A1_Assesment__incomplete_sequential_modeling_lab_v2.ipynb`.
3. Run cells from top to bottom in order.

## Notebook Workflow

The notebook is organized into these major stages:

- **Initialization**: imports, random seeds, and device setup (CPU/GPU)
- **Dataset Construction**: in-notebook Bangla text corpus preparation
- **Preprocessing**:
  - character vocabulary building
  - `char -> index` and `index -> char` mapping
  - sliding-window training sequence generation
- **Modeling**: `BanglaLSTM` architecture (`Embedding -> Dropout -> LSTM -> Dropout -> Linear`)
- **Training**:
  - cross-entropy loss
  - Adam optimizer
  - cosine annealing scheduler
  - gradient clipping
- **Generation**: seed-based autoregressive character sampling with temperature control

## Model Configuration (Current Notebook Defaults)

- Sequence length: `60`
- Data step size: `4`
- Embedding dimension: `128`
- Hidden dimension: `512`
- LSTM layers: `2`
- Batch size: `128`
- Epochs: `30`
- Learning rate: `2e-3`

## Interpreting Temperature in Generation

- **Lower temperature** (for example `0.8-0.9`): more conservative, repetitive, and predictable text
- **Higher temperature** (for example `1.2+`): more diverse and creative, but potentially noisier output

## Expected Outputs

- Training loss curve plotted across epochs
- Multiple generated text samples for different seed words and temperatures

## Troubleshooting

- **CUDA not detected**: verify PyTorch GPU install and CUDA compatibility.
- **Notebook runs slowly**: reduce model size, epochs, or run on GPU.
- **Out of memory**: reduce batch size and hidden dimension.
- **Unstable generation quality**: train longer, enlarge dataset, or tune temperature.

## Suggested Improvements

- Move hardcoded dataset into external text files
- Add train/validation split and validation metrics
- Add checkpoint saving and loading
- Add TensorBoard logging
- Package generation as a reusable Python module

## License

This project currently has no explicit license file.
Add a `LICENSE` file (for example MIT) before public distribution.

## Acknowledgment

The notebook uses Bangla literary text snippets for educational sequence-modeling purposes.

---

If you want, I can also add:

- `requirements.txt`
- `.gitignore` for Jupyter and virtual environments
- a cleaned, submission-ready notebook checklist section
