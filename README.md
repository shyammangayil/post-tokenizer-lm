# Beyond Tokens: Exploring Tokenizer-Free Language Models

> A research-oriented notebook that progressively removes traditional assumptions in language modeling, exploring recurrent architectures, byte-level representations, bit-level encodings, and hierarchical sequence processing.

---

## Motivation

Modern Large Language Models (LLMs) almost universally rely on **tokenization**. Text is segmented into discrete units (tokens) before being processed by the neural network.

But is tokenization fundamentally necessary?

This notebook investigates that question by progressively replacing or eliminating traditional language model components while keeping the rest of the architecture as stable as possible.

Instead of treating tokenization as a fixed preprocessing step, the notebook explores multiple representation strategies and asks:

- Can a language model operate directly on bytes?
- Can binary representations replace learned embeddings?
- Can hierarchical representations recover efficiency lost by removing tokenization?
- How much of a language model's success depends on its input representation versus its sequence model?

---

# Objectives

The notebook explores three independent dimensions:

1. **Sequence Modeling**
    - Transformer
    - GRU (Recurrent Neural Networks)

2. **Input Representation**
    - Character-level
    - Byte-level
    - Bit-level
    - Learned byte encodings

3. **Architectural Hierarchy**
    - Flat sequence processing
    - Local hierarchical encoding

Rather than proposing a single "best" architecture, the notebook provides a series of experiments that isolate architectural decisions.

---

# Evolution of the Models

## 1. Character-Level Language Model

The notebook begins with a traditional character-level autoregressive language model.

```
Characters
      │
Embedding
      │
Language Model
      │
Next Character
```

Characteristics:

- Small vocabulary
- Simple preprocessing
- Educational baseline

---

## 2. GRU Language Model

The Transformer is replaced with a recurrent architecture.

```
Characters
      │
Embedding
      │
GRU
      │
Linear
      │
Softmax
```

Purpose:

- Investigate recurrence as an alternative sequence model.
- Demonstrate linear-time sequence processing.
- Compare recurrence against attention.

---

## 3. Byte-Level Language Model

Tokenization is completely removed.

Instead of

```
"The"
```

the model receives

```
84 104 101
```

(the UTF-8 bytes).

Architecture:

```
Bytes (0–255)

        │

Embedding(256)

        │

GRU

        │

Prediction
```

Advantages:

- No tokenizer
- Universal language support
- Fixed vocabulary (256 symbols)

Trade-offs:

- Longer sequences
- More prediction steps
- Increased training time

---

## 4. MLP Byte Representation

Instead of relying solely on a lookup table, byte representations are transformed through a small neural network before entering the recurrent model.

```
Byte

↓

Embedding

↓

MLP

↓

GRU
```

Purpose:

- Investigate whether richer preprocessing improves byte representations.

---

## 5. One-Hot Byte Projection

Instead of a learned embedding lookup:

```
Byte ID
```

becomes

```
One-Hot Vector

↓

Linear Projection

↓

GRU
```

This experiment demonstrates the relationship between embedding tables and linear projections.

---

## 6. Bit-Level Encoding

Bytes are decomposed into their binary representation.

Example:

```
84

↓

01010100
```

Architecture:

```
Bits

↓

Encoder

↓

Dense Representation

↓

GRU
```

Purpose:

Instead of learning arbitrary byte embeddings, allow the model to exploit the internal binary structure of bytes.

---

## 7. Local Hierarchical Encoder

Rather than processing every byte independently, groups of bytes are first summarized.

```
16 Bytes

↓

Local Encoder

↓

Summary Vector

↓

Language Model
```

Motivation:

Large language models struggle with extremely long byte sequences.

Hierarchical encoding compresses local information before higher-level processing.

This represents a first step toward hierarchical byte language models.

---

# Research Questions

The notebook investigates questions such as:

- Is tokenization necessary?
- How much longer are byte sequences?
- Does binary structure contain useful information?
- Can hierarchy compensate for removing tokenization?
- How do recurrent models behave under different input representations?

---

# Comparison of Representations

| Representation | Vocabulary | Tokenizer Required | Sequence Length | Complexity |
|---------------|-----------:|-------------------|----------------:|-----------:|
| Character | Small | No | Medium | Low |
| Byte | 256 | No | High | Medium |
| Bit | 2 | No | Very High | High |
| Token | Variable | Yes | Low | Medium |

---

# Comparison of Architectures

| Architecture | Memory | Parallelism | Long Context |
|--------------|--------|-------------|--------------|
| GRU | Constant | Sequential | Moderate |
| Transformer | Quadratic | Excellent | Excellent |
| Hierarchical Encoder | Reduced | Mixed | Better |

---

# Key Takeaways

The notebook demonstrates that modern language models can be viewed as combinations of three independent choices:

1. **Representation**

    - Characters
    - Tokens
    - Bytes
    - Bits

2. **Sequence Model**

    - RNN
    - GRU
    - Transformer

3. **Hierarchy**

    - Flat
    - Local
    - Multi-scale

Changing one component at a time makes it possible to understand its individual contribution.

---

# Future Work

Potential extensions include:

- Hierarchical multi-level byte encoders
- State Space Models (e.g., Mamba)
- Continuous latent language models
- Learned segmentation networks
- External memory architectures
- Hybrid local-attention/global-recurrence models
- Compression-aware language modeling
- Retrieval-augmented recurrent models

---

# Educational Value

This notebook is intended as an experimental playground rather than a production language model.

Its primary goal is to help understand:

- why tokenizers exist,
- what happens when they are removed,
- how different representations influence learning,
- and how language models can be redesigned from first principles.

---

# References

- Karpathy's NanoGPT
- Byte-Level Language Models
- Hierarchical Byte Modeling
- Recurrent Neural Networks
- State Space Models
- Tokenizer-Free Language Modeling