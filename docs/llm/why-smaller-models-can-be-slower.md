# Understanding the video — Why smaller AI models can be slower

[Sam Witteveen’s video](https://youtu.be/Cnm1S_POLoI) · [Companion guide to weights, layers and parameters](weights-layers-and-parameters.md)

A small model can take longer to answer because it does more work per token, generates more tokens, or both. Model size alone cannot tell you how quickly an agent will finish a job.

This conceptual guide follows the [creator’s published chapters](https://chooseto.ai/watch/Cnm1S_POLoI). Direct transcript access was unavailable. The examples are illustrative and omit model-specific benchmark results.

## 1. [Looped transformers](https://youtu.be/Cnm1S_POLoI?t=73)

A conventional dense transformer usually gives each block its own learned weights. Information passes through each block in sequence.

```mermaid
flowchart LR
 A[Input] --> B[Block 1] --> C[Block 2] --> D[Block 3] --> E[Prediction]
```

A looped transformer runs some or all blocks again. On the next pass they receive the internal representation produced by the previous pass.

```mermaid
flowchart TD
 A[Input] --> B[Shared block stack] --> C{Final pass?}
 C -->|No| B
 C -->|Yes| D[Prediction]
```

The [configuration discussed in the video](https://huggingface.co/Nanbeige/Nanbeige4.3-3B/blob/main/config.json) specifies 22 layers and two passes.

| Property | Conventional example | Looped example |
|---|---:|---:|
| Unique layers | 44 | 22 |
| Passes | 1 | 2 |
| Layer executions | 44 | 44 |
| Unique block weights for equal-width identical designs | 100% | 50% |
| Approximate block computation | High | Similarly high |

The GPU still performs the repeated calculations. Equal effective depth also gives no guarantee of equal quality.

| Term | Meaning |
|---|---|
| Weight sharing | Reusing learned parameters across computations |
| Recurrence | Feeding an intermediate result back through a process |
| Effective depth | Number of sequential layer applications |
| Hidden state | Current numerical representation of information |
| Latent reasoning | Internal computation that can refine a result without producing additional text |
| Parameter efficiency | Capability achieved for a given parameter count |

## 2. [Mixture of Experts](https://youtu.be/Cnm1S_POLoI?t=179)

An expert is typically a feed-forward network inside a larger model. A learned router selects a subset of experts for each token at each routed layer. Experts can specialise without mapping neatly to human categories like coding or translation.

```mermaid
flowchart TD
 A[Token representation] --> B[Router]
 B --> C[Expert 1]
 B -. skipped .-> D[Expert 2]
 B --> E[Expert 3]
 B -. skipped .-> F[Expert 4]
 C --> G[Combine weighted results]
 E --> G
```

In **15B-A2.5B**, 15 billion parameters are stored and approximately 2.5 billion participate per token. The [model card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) describes 160 routed experts per MoE layer, with 16 selected and one shared expert.

| Term | Meaning |
|---|---|
| Dense | Nearly all core weights participate for every token |
| Sparse | Only selected parts of the network activate |
| Router or gating network | Scores and selects experts |
| Top-K routing | Chooses the K highest-ranked experts |
| Shared expert | Runs for every token in that layer |
| Routed expert | Runs when selected |
| Active parameters | Weights involved in a given token’s computation |
| Expert offloading | Keeping some experts outside GPU memory and transferring or executing them as needed |
| Expert prefetching | Predicting which experts will be needed and loading them early |

## 3. Comparing the architectures

| Characteristic | Dense | Looped | Sparse MoE |
|---|---|---|---|
| Strategy | Use full network | Reuse weights | Select weights |
| Weight storage | Scales with size | Low for effective depth | High relative to active count |
| Work per token | Full network | Repeated passes | Selected experts plus shared components |
| Advantage | Simplicity | Smaller weight footprint | Less work for a given total size |
| Trade-off | Scaling cost | Sequential computation | Routing and data movement |
| CPU offloading | Possible | Possible | Can place individual experts separately |

Imagine an entire department working on each problem, a smaller team reviewing its work repeatedly, or a large organisation assigning selected specialists. The designs can also be combined. A recurrent model could use MoE layers.

## 4. [Raw inference speed](https://youtu.be/Cnm1S_POLoI?t=360)

```mermaid
flowchart LR
 A[Prompt] --> B[Prefill] --> C[First token] --> D[Decode] --> E[Answer]
```

**Prefill** processes the system prompt, history, retrieved documents, tools and user input. Many positions can be processed in parallel. **Decode** generates the continuation, ordinarily one token at a time. Each new token depends on the preceding context. [NVIDIA’s inference guide](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)

| Metric | Meaning | Preferred |
|---|---|---|
| PP/s | Prompt tokens processed per second | Higher |
| TG/s | Generated tokens per second | Higher |
| TPS | Tokens per second, check which phase | Higher |
| TTFT | Time to first token | Lower |
| TPOT | Time per output token | Lower |
| Latency | Waiting time per request | Lower |
| Throughput | Total work per unit time | Higher |
| Wall-clock time | Actual elapsed time | Lower |
| E2E latency | Time from request through completion | Lower |

## 5. [Reasoning tokens and token efficiency](https://youtu.be/Cnm1S_POLoI?t=413)

| Hypothetical measurement | A | B |
|---|---:|---:|
| Generation speed | 100 t/s | 40 t/s |
| Reasoning tokens | 8,000 | 1,000 |
| Answer tokens | 500 | 500 |
| Total generated | 8,500 | 1,500 |
| Generation time | 85 s | 37.5 s |
| Correct answer | Yes | Yes |

Divide total generated tokens by generation speed. A produces tokens 2.5 times faster, yet B finishes in less than half the time. This excludes prefill and tool delays.

| Term | Explanation |
|---|---|
| Reasoning tokens | Generated intermediate problem-solving steps |
| Thinking budget | Allowance for reasoning work |
| Chain of thought | Intermediate reasoning expressed in tokens |
| Overthinking | Spending unnecessary computation on a solution |
| Test-time compute | Computation used while solving a problem at inference |
| Token efficiency | How economically tokens are used to achieve a result |
| Time to solution | Elapsed time to a correct, usable result |

| Property | Internal loops | Reasoning tokens |
|---|---|---|
| Mechanism | Repeat layers | Successive decoding |
| Adds generated tokens | No | Yes |
| Uses more computation | Yes | Yes |
| Extends token sequence | No | Yes |
| Can increase KV storage | Architecture dependent | Yes for ordinary full attention |

Both mechanisms can operate together.

## 6. [Coding agents](https://youtu.be/Cnm1S_POLoI?t=534)

```mermaid
flowchart TD
 A[Objective] --> B[Inspect files] --> C[Plan changes] --> D[Edit code] --> E[Run tests]
 E --> F{Passed?}
 F -->|No| G[Analyse failure] --> D
 F -->|Yes| H[Complete]
```

| Term | Meaning |
|---|---|
| Agentic | Pursuing an objective through multiple actions |
| Agent loop | Repeatedly decide, act and observe |
| Harness | Software managing tools, execution, model and context |
| Tool calling | Structured request for an external function |
| Tool chaining | Feeding one tool’s results into subsequent actions |
| Trajectory | Complete sequence of decisions, actions and observations |
| Sub-agent | Separately managed agent handling delegated work |
| Orchestrator | Coordinates agents and tasks |

Twenty sequential calls with ten seconds of unnecessary reasoning each add three minutes and twenty seconds.

## 7. [Tool chains and planted errors](https://youtu.be/Cnm1S_POLoI?t=587)

A planted error deliberately tests recovery. Imagine an Excel agent opening a workbook, reading transactions and calculating monthly totals. A required column is missing. The agent should inspect the available headers, establish whether a column was renamed, correct the calculation and validate the totals.

| Capability | Question |
|---|---|
| Error recovery | Can it continue after failure? |
| Self-correction | Can it repair its own mistakes? |
| Grounding | Does evidence support the decision? |
| Tool adherence | Does the call follow the tool definition? |
| Adaptability | Can it revise its plan? |
| Verification | Did it check the result? |
| Termination | Does it know when to stop? |

For automation, include unexpected workbook structures and failed commands in evaluations.

## 8. [CPU and GPU inference](https://youtu.be/Cnm1S_POLoI?t=715)

| Characteristic | Compute-bound | Memory-bandwidth-bound |
|---|---|---|
| Bottleneck | Arithmetic | Moving data |
| Useful specification | FLOPS | GB/s |
| Typical example | Large prompt prefill | Single-user decoding |
| Improvement | Faster calculations | Faster memory or fewer bytes moved |

Batching, architecture and implementation can change the bottleneck.

| Term | Meaning |
|---|---|
| FLOPs | Count of floating-point operations |
| FLOPS | Floating-point operations per second |
| Memory bandwidth | Data transferred per second |
| VRAM | Dedicated graphics memory |
| DRAM | Memory technology commonly used for system RAM |
| PCIe | Interconnect linking devices such as discrete GPUs to the host |
| Offloading | Moving storage or work to another device |
| Arithmetic intensity | Operations per byte transferred |

## 9. [Long inputs and KV cache](https://youtu.be/Cnm1S_POLoI?t=745)

**Runtime memory ≈ weights + KV cache + working buffers.**

A query describes what the current token seeks. Keys provide matching information. Values carry information to retrieve. Caching earlier keys and values avoids recalculating them during decoding.

Repeated passes can produce different hidden states and require separate cache entries even when their weights are identical. [Worked cache calculation](https://www.ozercemkelahmet.com/articles/nanbeige-4-3-3b-looped-open-model-guide)

| Illustrative context | A, larger cache | B, smaller cache |
|---|---:|---:|
| Weights alone | 3 GB | 9 GB |
| 8K | 4.5 GB | 9.25 GB |
| 32K | 9 GB | 10 GB |
| 64K | 15 GB | 11 GB |
| 128K | 27 GB | 13 GB |

These examples exclude buffers. A starts smaller and eventually consumes more memory.

| Term | Meaning |
|---|---|
| Context window | Maximum supported sequence length |
| Context utilisation | Tokens currently occupying the window |
| KV quantisation | Storing cached values at reduced precision |
| GQA | Grouped Query Attention shares KV heads among groups of query heads |
| MQA | Multi-Query Attention uses one shared KV head |
| Prefix caching | Reusing processed common prompt prefixes |
| FlashAttention | Attention implementation reducing memory traffic and intermediate storage |

In llama.cpp, `--cache-type-k q8_0 --cache-type-v q8_0` controls cache precision separately from weight precision.

## 10. [Fixed and running costs](https://youtu.be/Cnm1S_POLoI?t=875)

Fixed requirements include weight storage, loading, initialisation and persistent allocations. Running costs include computation, bandwidth, cache growth, reasoning, tool calls, power and time.

| Architecture | Fixed weight cost | Running cost |
|---|---|---|
| Small dense | Low | Relatively low |
| Large dense | High | High |
| Looped | Potentially low | Higher than size suggests |
| Sparse MoE | Potentially high | Lower than total size suggests |

When VRAM is plentiful, sparse execution can help. When memory is scarce, repeated computation may be acceptable. For concurrent agents, evaluate aggregate throughput and per-session cache use.

## 11. [Disabling thinking](https://youtu.be/Cnm1S_POLoI?t=930)

Thinking mode generates intermediate reasoning. Direct mode attempts an immediate answer. Adaptive reasoning adjusts effort to the task. Budgeted reasoning imposes an allowance. Available controls vary by model.

| Task | Suggested starting effort |
|---|---|
| Translation, formatting, JSON extraction, classification | Off |
| Summarisation, RAG query rewriting, simple tool selection | Off or low |
| Code generation | Medium |
| Debugging or unexpected tool failure | Medium or high |
| Architecture planning or complex maths | High |

Test these settings on representative tasks. Disabling explicit reasoning can leave internal transformer loops fully active.

## 12. Evaluating a local inference setup

| Metric | Priority | Reason |
|---|---|---|
| Success rate | Critical | Correctness |
| Time to correct solution | Critical | Actual waiting time |
| Tokens per successful task | Critical | Token efficiency |
| Tool-call reliability | Critical | Automation |
| Recovery rate | Critical | Autonomy |
| KV cache per 1K tokens | Very high | Long-context scaling |
| Concurrent agent throughput | Very high | Parallel work |
| Prompt processing speed | High | RAG and repositories |
| Generation speed | High | Decoding |
| Resident weight memory | High | Hardware fit |
| Energy per completed task | Medium | Operating cost |
| Parameter count alone | Low | Weak predictor of speed |

For sequential attempts, **successful tasks per hour ≈ 3,600 × success fraction ÷ mean seconds per attempt**. At 30 seconds and 90% success, expect about 108 successes per hour.

## Seven takeaways

1. Parameter count alone cannot predict compute.
2. Loops exchange extra computation for reduced weight storage.
3. Sparse MoE exchanges weight storage for selective computation.
4. Faster generation can still mean slower answers.
5. KV cache can exceed weight memory.
6. Internal depth and generated reasoning are separate.
7. Measure reliable task completion when evaluating agents.
