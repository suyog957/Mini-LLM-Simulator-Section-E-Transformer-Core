# ⚙️ Section E: Transformer Core (Mini-LLM Series)

## 🔍 Overview
This section explores the **core components** that follow the attention block in a Transformer architecture. These include:

- Residual Connections
- Layer Normalization
- Feed-Forward Networks (FFN)

All implemented in NumPy with line-by-line explanations and visual diagnostics.

---

## 🧠 Key Concepts

### Residual Connections
- Add the input back to the attention/FFN output.
- Helps gradients flow during training.

### Layer Normalization
- Normalizes inputs across features for each token.
- Stabilizes training and speeds up convergence.

### Feed-Forward Network (FFN)
- A 2-layer MLP applied independently to each token.
- Allows deeper, non-linear transformations post-attention.

---

## 📊 Visualizations

- Before vs. After LayerNorm plots
- FFN transformation effects per token

---

## ✅ Output
- `ffn_output_norm`: Final output of the Transformer block for the token sequence.

---

## 📌 Tags
`#LLM #TransformerCore #LayerNorm #FeedForward #GenAI #DeepLearning #NLP #ExplainableAI`
