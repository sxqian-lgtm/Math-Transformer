# Math Transformer

This repository contains a DS 542 Spring 2026 Project 3 notebook for training a decoder-only Transformer that evaluates arithmetic expressions step by step.

## Project Overview

The model learns to transform a parenthesized addition expression into a full reduction trace until it reaches the final integer answer.

Example:

```text
Input:  (((1+2)+1)+8)=
Output: (((1+2)+1)+8)=((3+1)+8)=(4+8)=12
```

The assignment starts from a baseline that works on 3 single-digit integers and asks you to scale the model to:

- 2 to 5 integers in an expression
- 1-digit, 2-digit, and 3-digit positive integers
- benchmark accuracy across the required evaluation settings

## Repository Contents

- `project3.ipynb`: main notebook for data generation, tokenization, model definition, training, benchmarking, and final export steps

Expected generated outputs during the project:

- `math.pt`: saved trained model weights
- `predict.py`: command-line script for running inference on input files

## Requirements

The notebook currently imports:

- Python 3
- PyTorch

If you are running locally, install PyTorch first based on your platform and CUDA setup:

```bash
pip install torch
```

You can also open the notebook in Google Colab using the badge embedded in `project3.ipynb`.

## How To Run

1. Open `project3.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Run the notebook cells in order.
3. Train the `MathTransformer` model.
4. Benchmark the model on the required `(n, digits)` combinations.
5. Save the trained weights to `math.pt`.
6. Implement and test `predict.py` for command-line inference.

## Benchmark Task

The notebook asks for accuracy results on these settings:

- `n = 2` with 1, 2, and 3 input digits
- `n = 3` with 1, 2, and 3 input digits
- `n = 4` with 1 and 2 input digits
- `n = 5` with 1 and 2 input digits

## Inference Goal

The final CLI should support:

```bash
python predict.py INPUT.txt
```

where each line in `INPUT.txt` is a prompt ending with `=`, and the program prints the full completed reduction trace.

## Notes

- The vocabulary is character-level and includes special tokens plus `()+0123456789=`.
- The model is a causal, decoder-only Transformer implemented with masked self-attention.
- This repository currently contains the notebook scaffold and README; trained weights and the prediction script are produced after completing the notebook workflow.
