# RSHallu: Dual-Mode Hallucination Evaluation for Remote-Sensing Multimodal Large Language Models with Domain-Tailored Mitigation
This repo provides the official implementation of the paper. The datasets and codes will be released successively in the future.

- RSHallu: Dual-Mode Hallucination Evaluation for Remote-Sensing Multimodal Large Language Models with Domain-Tailored Mitigation
  - [ℹ️ Introduction](#ℹ️-introduction)

## ℹ️ Introduction
Multimodal large language models (MLLMs) are increasingly adopted in remote sensing (RS) and have shown strong performance on tasks such as RS visual grounding (RSVG), RS visual question answering (RSVQA), and multimodal dialogue. However, hallucinations, which are responses inconsistent with the input RS images, severely hinder their deployment in high-stakes scenarios (e.g., emergency management and agricultural monitoring) and remain under-explored in RS. In this work, we present **RSHallu**, a systematic study with three deliverables:
(1) we formalize RS hallucinations with an RS-oriented taxonomy and introduce \emph{image-level hallucination} to capture RS-specific inconsistencies beyond object-centric errors (e.g., modality, resolution, and scene-level semantics);
(2) we build a hallucination benchmark \textbf{RSHalluEval} (2,023 QA pairs) and enable \emph{dual-mode checking}, supporting high-precision cloud auditing and low-cost reproducible local checking via a compact checker fine-tuned on \textbf{RSHalluCheck} dataset (15,396 QA pairs);
(3) we introduce a domain-tailored dataset \textbf{RSHalluShield} (30k QA pairs) for training-friendly mitigation and further propose training-free plug-and-play strategies, including decoding-time logit correction and RS-aware prompting.
Across representative RS-MLLMs, our mitigation improves the hallucination-free rate by up to 21.63 percentage points under a unified protocol, while maintaining competitive performance on downstream RS tasks (RSVQA/RSVG).
![# RSHallu框架图](assets/framework.png)
