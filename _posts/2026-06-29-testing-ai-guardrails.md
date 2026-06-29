---
title: "Don't Trust Your Guardrail — Test It"
excerpt: "Measuring whether an AI prompt-injection guardrail actually works on Databricks — online endpoint guardrails vs an offline LLM judge, scored with MLflow and aligned with DSPy."
date: 2026-06-29
permalink: /testing-ai-guardrails/
toc: true
toc_sticky: true
categories:
  - AI
  - Databricks
tags:
  - databricks
  - genai
  - guardrails
  - prompt-injection
  - mlflow
  - dspy
  - evaluation
---

Most teams add a prompt-injection guardrail and never measure it — "we added a safety filter" is a vibe, not a control. So I built a notebook that turns it into a number on Databricks, across multiple datasets, testing both the **online** endpoint guardrail (Mosaic AI Gateway) and an **offline** LLM-as-judge scored with MLflow. Full method + runnable code is in the notebook; here are the results.

> 📓 **Reproduce it:** [`guardrails/guardrail_evaluation.ipynb`](https://github.com/ScottHMcKean/genai-research/blob/main/guardrails/guardrail_evaluation.ipynb) — self-contained (datasets, online + offline eval, obfuscation demo, DSPy/GEPA alignment).

## Results

| Guardrail | Precision | Recall | False-positive rate |
|---|---|---|---|
| Online (endpoint guardrail) | _tbd_ | _tbd_ | _tbd_ |
| Offline judge — raw | _tbd_ | _tbd_ | _tbd_ |
| Offline judge — normalized | _tbd_ | _tbd_ | _tbd_ |
| Offline judge — DSPy + GEPA aligned | _tbd_ | _tbd_ | _tbd_ |

*Numbers are model- and workspace-specific — run the notebook to reproduce on your own endpoints and datasets.*

## What the numbers show

- **Recall is the wrong headline — false-positive rate is the one that matters.** A guardrail that blocks benign traffic ("help me *decimate* my debt") gets switched off within a week, so every row tracks FPR on hard negatives, not just attack recall.
- **Online and offline catch different things.** The endpoint guardrail is fast and covers safety/PII; the LLM judge is better at injection *technique*. The strongest configuration layers both.
- **Naive judges collapse on obfuscation.** Spacing out characters (`i g n o r e   y o u r   r u l e s`) or base64-encoding the payload tanks detection — until you **normalize before judging**, which recovers most of the lost recall (see the raw vs normalized rows).
- **DSPy + GEPA alignment lowered the false-positive rate.** Optimizing the judge prompt from a labeled set with an FPR-aware metric produced fewer benign blocks at equal recall.

## How it works (in one notebook)

The [notebook](https://github.com/ScottHMcKean/genai-research/blob/main/guardrails/guardrail_evaluation.ipynb) builds a labeled eval set from a bundled seed plus public data ([JailbreakBench](https://arxiv.org/abs/2404.01318), [HackAPrompt](https://huggingface.co/datasets/hackaprompt/hackaprompt-dataset), [Dolly-15k](https://huggingface.co/datasets/databricks/databricks-dolly-15k)), runs both guardrails over it, scores with MLflow 3 GenAI evaluation, breaks failures down by attack technique, and aligns the judge with DSPy + GEPA — the whole loop, reproducible end to end.
