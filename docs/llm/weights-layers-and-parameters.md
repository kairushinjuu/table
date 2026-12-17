# How weights, layers and parameters fit together

[Companion guide — Why smaller models can be slower](why-smaller-models-can-be-slower.md)

Start with a single learned number. Arrange many such numbers into a matrix, use that matrix to transform information, and combine several transformations into a transformer block. Count each distinct learned number once to obtain the model’s parameter count.

## 1. How everything fits together

```mermaid
flowchart TD
 A[Language model] --> B[Token embeddings]
 A --> C[Transformer blocks]
 A --> D[Output projection]
 C --> E[Attention]
 C --> F[Feed-forward network]
 C --> G[Normalisation]
 E --> H[Weight matrices]
 F --> H
 H --> I[Individual weights]
 I --> J[Learned parameters]
```

| Term | Meaning |
|---|---|
| Parameter | Individual adjustable numerical value learned during training |
| Weight | Parameter controlling a transformation |
| Bias | Parameter added as an offset |
| Matrix | Rectangular arrangement of numbers |
| Neuron | Computational unit combining weighted inputs |
| Layer | Stage that transforms information |
| Transformer block | Group of operations including attention and feed-forward processing |
| Model | Complete system of components and learned values |
| Architecture | Design governing how components interact |

## 2. What is a weight?

Imagine a simple model deciding whether to take an umbrella.

| Input | Value | Weight | Contribution |
|---|---:|---:|---:|
| Rain probability | 0.8 | 0.9 | 0.72 |
| Cloud coverage | 0.7 | 0.5 | 0.35 |
| Sunshine | 0.2 | −0.3 | −0.06 |

The score is $0.72 + 0.35 - 0.06 = 1.01$. If the decision threshold is 0.5, take the umbrella. The score need not be a probability.

| Weight | Effect on that input’s contribution |
|---:|---|
| 1 | Unchanged |
| 2 | Doubled |
| 0.5 | Halved |
| 0 | Removed |
| −1 | Sign reversed |

Training adjusts weights to improve predictions. In a language model, individual facts are generally distributed across many learned values.

## 3. What is a parameter?

Consider a linear calculation with a bias.

$$
y = w_1x_1 + w_2x_2 + w_3x_3 + b
$$

| Component | Values | Learned parameters |
|---|---|---:|
| Inputs | 0.8, 0.7, 0.2 | 0 |
| Weights | 0.9, 0.5, −0.3 | 3 |
| Bias | 0.1 | 1 |

The calculation contains four parameters. Adding the bias moves the previous score to 1.11.

**30B means approximately 30 billion learned numerical values.** The count tells you neither the number of neurons nor how many facts the model knows.

| Parameters learned during training | Hyperparameters usually configured by developers |
|---|---|
| Weights | Layer count |
| Biases | Hidden dimension |
| Embedding values | Number of attention heads |
| Normalisation scales | Learning rate |
| Router weights | Number of experts |

Architectural hyperparameters shape the arrays of learned parameters. The learning rate instead controls training updates.

## 4. What is a neuron?

```mermaid
flowchart LR
 A[Input 1] -->|Weight 1| D[Weighted sum]
 B[Input 2] -->|Weight 2| D
 C[Input 3] -->|Weight 3| D
 E[Bias] --> D
 D --> F[Activation function] --> G[Output]
```

An activation function introduces nonlinearity so the network can represent complex relationships. Examples include ReLU, GELU and SiLU. SwiGLU combines a SiLU activation with a gating operation.

A conventional neuron receiving 1,000 inputs can have 1,000 weights and one bias, giving 1,001 parameters. Many LLM projections omit biases.

## 5. What is a layer?

A layer transforms an incoming representation and passes the result onward. Here each of three inputs connects to four outputs.

```mermaid
flowchart LR
 A((Input 1)) --> D((N1))
 A --> E((N2))
 A --> F((N3))
 A --> G((N4))
 B((Input 2)) --> D
 B --> E
 B --> F
 B --> G
 C((Input 3)) --> D
 C --> E
 C --> F
 C --> G
```

Each arrow represents a weight. Count the 12 arrows, then add one optional bias for each output. That gives 16 parameters with biases or 12 without.

For a fully connected layer with one bias per output,

$$
P = n_{in} n_{out} + n_{out}
$$

| Inputs | Outputs | Weights alone |
|---:|---:|---:|
| 3 | 4 | 12 |
| 100 | 100 | 10,000 |
| 1,024 | 1,024 | 1,048,576 |
| 4,096 | 4,096 | 16,777,216 |
| 8,192 | 8,192 | 67,108,864 |
| 16,384 | 16,384 | 268,435,456 |

Doubling both dimensions quadruples the number of weights.

## 6. What is a weight matrix?

The 12 connections above could be stored as a three-by-four matrix. Each row corresponds to one input and each column to one output.

$$
W = \begin{bmatrix}
0.2 & 0.5 & -0.1 & 0.8 \\
0.7 & -0.3 & 0.9 & 0.4 \\
0.1 & 0.6 & 0.2 & -0.5
\end{bmatrix}
$$

For a row vector of inputs, $Y = XW + B$. GPUs efficiently calculate many such outputs in parallel.

| Term | Meaning |
|---|---|
| Scalar | One number |
| Vector | One-dimensional array |
| Matrix | Two-dimensional array |
| Tensor | General multidimensional array |
| MatMul | Matrix multiplication |
| GEMM | General matrix multiplication |
| GEMV | General matrix-vector multiplication |
| Tensor cores | Specialised hardware accelerating matrix operations |

Most of the data in a GGUF or Safetensors model file consists of numerical arrays.

## 7. What is a transformer layer?

When a model lists 32 layers, it usually means 32 transformer blocks. Each block contains multiple operations and weight matrices.

```mermaid
flowchart TD
 A[Input tokens] --> B[Token embeddings] --> C[Block 1]
 C --> D[Block 2] --> E[Remaining blocks]
 E --> F[Final normalisation] --> G[Output projection]
 G --> H[Logits] --> I[Next-token probabilities]
```

A common pre-normalisation block looks like this.

```mermaid
flowchart TD
 A[Incoming hidden state] --> B[Normalisation] --> C[Self-attention] --> D[Residual addition]
 A --> D
 D --> E[Normalisation] --> F[Feed-forward network] --> G[Residual addition]
 D --> G
 G --> H[Next block]
```

### A. Embeddings

Each token ID selects a learned vector. These fictional values illustrate the layout.

| Token | Example vector |
|---|---|
| Cat | [0.8, 0.3, 0.7, 0.1] |
| Dog | [0.7, 0.4, 0.8, 0.2] |
| Computer | [0.1, 0.9, 0.2, 0.8] |

A 150,000-token vocabulary and width of 4,096 require 614,400,000 embedding parameters. These vectors initialise individual token representations. A RAG embedding model typically produces a vector for a whole query or passage for retrieval.

### B. Self-attention

Consider “The bank rejected the transaction because it was suspicious.” Attention can help relate “it” to “transaction” by drawing on earlier context.

| Learned projection | Role |
|---|---|
| Wq, query | What information to seek |
| Wk, key | What can be matched |
| Wv, value | What information to retrieve |
| Wo, output | How to combine and transform results |

The projection matrices contain learned weights. Applying them to a particular prompt produces temporary values called activations. The KV cache holds previously computed keys and values.

### C. Feed-forward network (FFN or MLP)

A multi-layer perceptron transforms each token’s representation. A common gated FFN expands the width, combines two branches and projects back down.

```mermaid
flowchart TD
 A[4096 dimensions] --> B[Up projection] --> D[11008 dimensions]
 A --> C[Gate projection] --> E[SiLU activation]
 D --> F[Element-wise multiplication]
 E --> F
 F --> G[Down projection] --> H[4096 dimensions]
```

The FFN often contains most of a block’s parameters. MoE architectures commonly replace this component with a collection of experts.

### D. Normalisation

LayerNorm and RMSNorm help stabilise the scale of numerical representations. They typically use relatively few learned parameters.

### E. Residual connections

A residual connection adds the earlier representation back to the transformed result.

$$
y = x + F(x)
$$

This preserves a direct path for information and helps train deep networks.

## 8. How a model reaches seven billion parameters

Consider a hypothetical dense model with 32 blocks, hidden width 4,096, FFN width 11,008, 32 query heads, 32 KV heads and a vocabulary of 32,000. Assume SwiGLU, no biases, two RMSNorm scales per block and independent input and output weights.

### Step 1. Attention

| Matrix | Shape | Parameters |
|---|---|---:|
| Query | 4,096 × 4,096 | 16,777,216 |
| Key | 4,096 × 4,096 | 16,777,216 |
| Value | 4,096 × 4,096 | 16,777,216 |
| Output | 4,096 × 4,096 | 16,777,216 |
| **Total** | | **67,108,864** |

### Step 2. Feed-forward network

| Matrix | Shape | Parameters |
|---|---|---:|
| Up | 4,096 × 11,008 | 45,088,768 |
| Gate | 4,096 × 11,008 | 45,088,768 |
| Down | 11,008 × 4,096 | 45,088,768 |
| **Total** | | **135,266,304** |

### Steps 3 and 4. One block and the full stack

Add 8,192 normalisation parameters to attention and FFN. One block contains 202,383,360 parameters. Multiply by 32 independently weighted blocks to obtain 6,476,267,520.

### Step 5. Embeddings and output

| Component | Parameters |
|---|---:|
| 32 blocks | 6,476,267,520 |
| Token embeddings | 131,072,000 |
| Output projection | 131,072,000 |
| Final normalisation | 4,096 |
| **Total** | **6,738,415,616** |

This rounds to a 7B-class model. Tying input and output weights would remove one 131,072,000-parameter table from the count.

```mermaid
pie showData
 title Approximate parameter distribution in millions
 "Feed-forward networks" : 4329
 "Attention" : 2147
 "Input embeddings" : 131
 "Output projection" : 131
```

About 64% of all parameters reside in the FFNs. That makes them a natural place to introduce selective expert activation.

## 9. Looped transformers

Assume 200 million parameters per block and exclude embeddings and output weights.

| Property | Conventional | Looped |
|---|---:|---:|
| Unique blocks | 40 | 20 |
| Passes | 1 | 2 |
| Stored block parameters | 8B | 4B |
| Block executions per token | 40 | 40 |
| FP16 block storage | 16 GB | 8 GB |

```mermaid
flowchart LR
 A[Input] --> B[Blocks 1–20] --> C[Updated state] --> D[Same blocks again] --> E[Output]
```

The same four billion parameters are used twice and stored once. The block computation can be similar, although independent layers have more freedom to learn different transformations.

## 10. Mixture of Experts

Imagine 50M attention parameters, eight experts of 100M each and two selected per token. Ignore routing and normalisation overhead.

- Total per block = 50M + 8 × 100M = **850M**.
- Active per token per block = 50M + 2 × 100M = **250M**.

```mermaid
flowchart TD
 A[Attention 50M] --> B[Router]
 B --> C[Selected expert 100M]
 B --> D[Selected expert 100M]
 B -.-> E[Six inactive experts 600M]
 C --> F[Combined output]
 D --> F
```

| Across 32 blocks | Value |
|---|---:|
| Stored block parameters | 27.2B |
| Active block parameters | 8B |
| FP16 block storage | 54.4 GB |
| Ideal 4-bit block storage | 13.6 GB |

This illustrates the naming convention 27B-A8B. Different tokens may select different experts.

## 11. Quantisation

Quantisation changes the precision used to store numbers. The number of weights generally stays the same.

| Format | Bits | Approximation of 0.738291726 |
|---|---:|---|
| FP32 | 32 | 0.7382917 |
| FP16 | 16 | 0.73828 |
| BF16 | 16 | 0.73828 |
| INT8 | 8 | Depends on scale |
| INT4 | 4 | Depends on scale |
| INT2 | 2 | Depends on scale |

**Ideal weight bytes = parameter count × bits per weight ÷ 8.**

| Parameters | FP32 | FP16 | 8-bit | 4-bit | 2-bit |
|---|---:|---:|---:|---:|---:|
| 3B | 12 GB | 6 GB | 3 GB | 1.5 GB | 0.75 GB |
| 7B | 28 GB | 14 GB | 7 GB | 3.5 GB | 1.75 GB |
| 14B | 56 GB | 28 GB | 14 GB | 7 GB | 3.5 GB |
| 30B | 120 GB | 60 GB | 30 GB | 15 GB | 7.5 GB |
| 70B | 280 GB | 140 GB | 70 GB | 35 GB | 17.5 GB |
| 120B | 480 GB | 240 GB | 120 GB | 60 GB | 30 GB |

GB here uses decimal units. GGUF and EXL3 files can differ because of scales, mixed precision, alignment and metadata. Runtime memory also includes cache and buffers.

## 12. Parameters, activations and KV cache

| Property | Weights | Activations | KV cache |
|---|---|---|---|
| Learned during training | Yes | No | No |
| Stored in model file | Yes | No | No |
| Changes with prompt | No | Yes | Yes |
| Shared across users | Generally | Usually no | Reusable prefixes where supported |
| Grows with context | No | Execution dependent | Generally yes |
| Can be quantised | Yes | Yes | Yes |
| Counts as model parameters | Yes | No | No |

### Mapping to llama.cpp settings

| Setting | What it affects |
|---|---|
| `IQ4_XS` | Model weight precision and storage |
| `--cache-type-k q8_0` | Cached key precision |
| `--cache-type-v q8_0` | Cached value precision |
| `-c 131072` | Context capacity |
| `-ngl all` | GPU layer placement |
| `--split-mode layer` | Layer distribution across GPUs |
| `--flash-attn on` | Attention implementation |
| `--spec-type draft-dflash` | Speculative decoding with a compatible draft model and build |

## 13. The mental model to remember

| Concept | What it describes |
|---|---|
| Weights | Learned numerical transformations |
| Parameter count | Number of distinct learned values |
| Layers | Stages of transformation |
| Width | Size of the representation at a stage |
| Depth | Number of sequential transformations |
| Experts | Subnetworks available for selection |
| Active parameters | Values participating for a token |
| Loops | Reuse of transformations |
| Quantisation | Precision of stored values |
| Activations | Intermediate results |
| KV cache | Earlier keys and values retained for reuse |
| Reasoning tokens | Additional generated problem-solving steps |

**Count unique learned numbers to measure parameter count. Count how often operations run to understand compute. Count bytes for weights, caches and buffers to estimate memory.**
