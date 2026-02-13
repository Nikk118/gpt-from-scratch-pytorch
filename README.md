# GPT From Scratch in PyTorch

This project implements a Generative Pretrained Transformer (GPT) language model from scratch using PyTorch. The model is trained on the Tiny Shakespeare dataset and learns to generate Shakespeare-style text using a character-level autoregressive transformer.

This implementation builds the core components manually without using pretrained models or transformer libraries.

---

## Features

- GPT-style decoder architecture implemented from scratch
- Masked multi-head self-attention
- Positional encoding
- Transformer blocks
- Feedforward neural networks
- Layer Normalization
- Character-level tokenizer
- Autoregressive text generation
- Temperature and top-k sampling
- Mixed precision training (AMP)
- GPU acceleration using CUDA
- Optimized execution using torch.compile

---
## Model Architecture

The model follows a decoder-only Transformer architecture similar to GPT:


Input Text (character sequence)
        │
        ▼
Token Embedding Layer
        │
        ▼
Positional Encoding
        │
        ▼
Transformer Block × 4
    ├── Masked Multi-Head Self-Attention
    ├── Feedforward Neural Network
    └── Layer Normalization
        │
        ▼
Final Layer Normalization
        │
        ▼
Linear Projection Layer
        │
        ▼
Output Probabilities (Next Character Prediction)
---

## Training Details

Dataset: Tiny Shakespeare  
Vocabulary size: 65 characters  
Sequence length: 64  
Hidden dimension: 128  
Transformer layers: 4  
Attention heads: 4  

Final performance:

Loss: ~0.87  
Perplexity: ~2.4  

---

## Example Generated Output

My lord, than your duty, made you well.

POMPEY:
Dare he had not more inhuman?

LUCIO:
She be warn awed shows.

ANGELO:
Nay, gentle Warwick, that knocks ronfound.

---

## Technologies Used

- Python
- PyTorch
- Google Colab
- CUDA GPU

---

## How to Run

1. Open the notebook:

```

gpt_from_scratch_pytorch.ipynb

```

2. Run all cells to train the model and generate text.

---

## Repository Structure

```

gpt-from-scratch-pytorch/
│
├── README.md
├── gpt_from_scratch_pytorch.ipynb

```

---

## Concepts Demonstrated

- Transformer architecture
- Self-attention mechanism
- Causal masking
- Autoregressive generation
- Neural network training
- GPU optimization

---

## Future Improvements

- Add residual connections
- Increase model size
- Flash Attention
- Token-level tokenizer

---

## Author

GitHub: https://github.com/Nikk118

```


