https://huggingface.co/unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF
# unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF · Hugging Face

**Learn how to run DeepSeek-R1-0528 correctly - Read our Guide.** (docs.unsloth.ai/basics/deepseek-r1-0528)

See our collection for all versions of R1 including GGUF, 4-bit & 16-bit formats.

Unsloth Dynamic 2.0 achieves superior accuracy & outperforms other leading quants.

# DeepSeek-R1-0528-Qwen3-8B Usage Guidelines

- For Ollama do `ollama run hf.co/unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF:Q4_K_XL` - it'll auto get the correct chat template and all settings
- Set the temperature between **0.5–0.7 (0.6 recommended)** to reduce repetition and incoherence.
- Set Top_P value of **0.95 (recommended)**
- R1-0528 uses the same chat template as the original R1 model:

```
<｜begin▁of▁sentence｜><｜User｜>What is 1+1?<｜Assistant｜>It's 2.<｜end▁of▁sentence｜><｜User｜>Explain more!<｜Assistant｜>
```

- For llama.cpp / GGUF inference, you should skip the BOS since it'll auto add it:

```
<｜User｜>What is 1+1?<｜Assistant｜>
```

- For complete detailed instructions, see our guide: unsloth.ai/blog/deepseek-r1-0528

# DeepSeek-R1-0528 Model Card

## 1. Introduction

The DeepSeek R1 model has undergone a minor version upgrade, with the current version being DeepSeek-R1-0528. In the latest update, DeepSeek R1 has significantly improved its depth of reasoning and inference capabilities by leveraging increased computational resources and introducing algorithmic optimization mechanisms during post-training. The model has demonstrated outstanding performance across various benchmark evaluations, including mathematics, programming, and general logic. Its overall performance is now approaching that of leading models, such as O3 and Gemini 2.5 Pro.

Compared to the previous version, the upgraded model shows significant improvements in handling complex reasoning tasks. For instance, in the AIME 2025 test, the model's accuracy has increased from 70% in the previous version to 87.5% in the current version. This advancement stems from enhanced thinking depth during the reasoning process: in the AIME test set, the previous model used an average of 12K tokens per question, whereas the new version averages 23K tokens per question.

Beyond its improved reasoning capabilities, this version also offers a reduced hallucination rate, enhanced support for function calling, and better experience for vibe coding.

## 2. Evaluation Results

### DeepSeek-R1-0528

For all our models, the maximum generation length is set to 64K tokens. For benchmarks requiring sampling, we use a temperature of 0.6, a top-p value of 0.95, and generate 16 responses per query to estimate pass@1.

| Category | Benchmark (Metric) | DeepSeek R1 | DeepSeek R1 0528 |
| --- | --- | --- | --- |
| General | MMLU-Redux (EM) | 92.9 | 93.4 |
|  | MMLU-Pro (EM) | 84.0 | 85.0 |
|  | GPQA-Diamond (Pass@1) | 71.5 | 81.0 |
|  | SimpleQA (Correct) | 30.1 | 27.8 |
|  | FRAMES (Acc.) | 82.5 | 83.0 |
|  | Humanity's Last Exam (Pass@1) | 8.5 | 17.7 |
| Code | LiveCodeBench (2408-2505) (Pass@1) | 63.5 | 73.3 |
|  | Codeforces-Div1 (Rating) | 1530 | 1930 |
|  | SWE Verified (Resolved) | 49.2 | 57.6 |
|  | Aider-Polyglot (Acc.) | 53.3 | 71.6 |
| Math | AIME 2024 (Pass@1) | 79.8 | 91.4 |
|  | AIME 2025 (Pass@1) | 70.0 | 87.5 |
|  | HMMT 2025 (Pass@1) | 41.7 | 79.4 |
|  | CNMO 2024 (Pass@1) | 78.8 | 86.9 |
| Tools | BFCL_v3_MultiTurn (Acc) | - | 37.0 |
|  | Tau-Bench (Pass@1) | - | 53.5(Airline)/63.9(Retail) |

### DeepSeek-R1-0528-Qwen3-8B

Meanwhile, we distilled the chain-of-thought from DeepSeek-R1-0528 to post-train Qwen3 8B Base, obtaining DeepSeek-R1-0528-Qwen3-8B. This model achieves state-of-the-art (SOTA) performance among open-source models on the AIME 2024, surpassing Qwen3 8B by +10.0% and matching the performance of Qwen3-235B-thinking.

|  | AIME 24 | AIME 25 | HMMT Feb 25 | GPQA Diamond | LiveCodeBench (2408-2505) |
| --- | --- | --- | --- | --- | --- |
| Qwen3-235B-A22B | 85.7 | 81.5 | 62.5 | 71.1 | 66.5 |
| Qwen3-32B | 81.4 | 72.9 | - | 68.4 | - |
| Qwen3-8B | 76.0 | 67.3 | - | 62.0 | - |
| Phi-4-Reasoning-Plus-14B | 81.3 | 78.0 | 53.6 | 69.3 | - |
| Gemini-2.5-Flash-Thinking-0520 | 82.3 | 72.0 | 64.2 | 82.8 | 62.3 |
| o3-mini (medium) | 79.6 | 76.7 | 53.3 | 76.8 | 65.9 |
| DeepSeek-R1-0528-Qwen3-8B | 86.0 | 76.3 | 61.5 | 61.1 | 60.5 |

## 3. Chat Website & API Platform

You can chat with DeepSeek-R1 on DeepSeek's official website: chat.deepseek.com, and switch on the button "DeepThink". We also provide OpenAI-Compatible API at DeepSeek Platform: platform.deepseek.com.

## 4. How to Run Locally

Please visit the DeepSeek-R1 repository for more information about running DeepSeek-R1-0528 locally.

Compared to previous versions of DeepSeek-R1, the usage recommendations for DeepSeek-R1-0528 have the following changes:

1. System prompt is supported now.
2. It is not required to add "<think>\n" at the beginning of the output to force the model into thinking pattern.

The model architecture of DeepSeek-R1-0528-Qwen3-8B is identical to that of Qwen3-8B, but it shares the same tokenizer configuration as DeepSeek-R1-0528. This model can be run in the same manner as Qwen3-8B, but it is essential to ensure that all configuration files are sourced from our repository rather than the original Qwen3 project.

### Temperature

In our web and application environments, the temperature parameter T_model is set to 0.6.

## 5. License

This code repository is licensed under MIT License. The use of DeepSeek-R1 models is also subject to MIT License. DeepSeek-R1 series (including Base and Chat) supports commercial use and distillation.

## GGUF quants (file sizes)

Model size: 8B params. Architecture: qwen3.

- 1-bit: UD-IQ1_S 2.27 GB, UD-IQ1_M 2.39 GB
- 2-bit: UD-IQ2_XXS 2.6 GB, Q2_K 3.28 GB, UD-IQ2_M 3.11 GB, Q2_K_L 3.43 GB, UD-Q2_K_XL 3.5 GB
- 3-bit: UD-IQ3_XXS 3.41 GB, Q3_K_S 3.77 GB, Q3_K_M 4.12 GB, UD-Q3_K_XL 4.31 GB
- 4-bit: IQ4_XS 4.58 GB, Q4_K_S 4.8 GB, IQ4_NL 4.79 GB, Q4_0 4.79 GB, Q4_1 5.25 GB, Q4_K_M 5.03 GB, UD-Q4_K_XL 5.12 GB
- 5-bit: Q5_K_S 5.72 GB, Q5_K_M 5.85 GB, UD-Q5_K_XL 5.88 GB
- 6-bit: Q6_K 6.73 GB, UD-Q6_K_XL 7.49 GB
- 8-bit: Q8_0 8.71 GB, UD-Q8_K_XL 10.8 GB
- 16-bit: BF16 16.4 GB

Downloads last month: 121,112.

Base model: deepseek-ai/DeepSeek-R1-0528-Qwen3-8B.
