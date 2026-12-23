# Transformers in Action

Chapter-by-chapter study notebooks for *Transformers in Action* (Nicole Koenigstein, Manning): a summary, the theory, and code that reproduces each main technique.

## How to read this repository
- The code is an independent, small-scale implementation. It is **not** a copy of the publisher's notebooks, whose licence does not allow redistribution. The originals are at https://github.com/Nicolepcx/transformers-in-action.
- Everything runs on a CPU with small or synthetic data, and the saved outputs come from real runs. Results show how a method works, not benchmark performance.
- Cells marked `RUN_PRETRAINED = False` use large pretrained models. They have **not** been run here; try them on a GPU (for example Google Colab).
- An AI assistant (Claude) was used to write the code and explanations.

## Chapters
| # | Notebook | What the chapter is about | Reproduced here |
|---|---|---|---|
| 1 | [The Need for Transformers](01_The_Need_for_Transformers.ipynb) | Why attention replaced recurrence | Gradient flow and timing, RNN vs attention |
| 2 | [A Deeper Look into Transformers](02_A_Deeper_Look_into_Transformers.ipynb) | Encoder, decoder and their parts | Positional encoding, attention variants, masking, encoder layer |
| 3 | [Model Families](03_Model_Families_and_Architecture_Variants.ipynb) | Decoder-only, encoder-only, encoder-decoder | BPE, KV cache, masked language modeling, similarity search |
| 4 | [Text Generation and Prompting](04_Text_Generation_and_Prompting.ipynb) | Decoding strategies and prompting | Greedy, beam, temperature, top-k, top-p, structured CoT, Tree-of-Thought search |
| 5 | [Preference Alignment and RAG](05_Preference_Alignment_and_RAG.ipynb) | Aligning behaviour and adding knowledge | SFT, DPO, ORPO, TF-IDF retrieval |
| 6 | [Multimodal Models](06_Multimodal_Models.ipynb) | Images, audio and video as tokens | Patches, contrastive learning, spectrogram classifier, frame sampling |
| 7 | [Efficient Small Language Models](07_Efficient_Small_Language_Models.ipynb) | Specializing small models | Imbalanced classification, distillation, Mixture of Experts |
| 8 | [Training and Evaluating LLMs](08_Training_and_Evaluating_LLMs.ipynb) | Tuning, adaptation, measurement | Successive halving, LoRA, quantization, metrics |
| 9 | [Optimizing and Scaling LLMs](09_Optimizing_and_Scaling_LLMs.ipynb) | Fitting large models into hardware | Low-rank analysis, memory, sharding, gradient accumulation, mixed precision |
| 10 | [Ethical and Responsible LLMs](10_Ethical_and_Responsible_LLMs.ipynb) | Explainability, safety, fairness | LIME, occlusion, guardrails, token penalty, statistical parity |

## Run
```bash
pip install -r requirements.txt
jupyter notebook
```
