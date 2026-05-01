# Evaluating Coordination Reasoning in Large Language Models Using Text-Based Scenarios

**Author:** Mst Nayma (mzn2002)
**Institution:** Columbia University
**Date:** April 2026

---

## Overview

This project investigates whether large language models can reason flexibly about coordination in zero-shot settings. Instead of embedding LLMs in simulation environments and measuring task reward, this project evaluates coordination reasoning directly through structured text-based scenarios across five real-world domains.

**Research Question:** Do LLMs reason flexibly in coordination tasks across different domains, or do they exhibit the same rigid patterns as traditional multi-agent RL systems?

**Models tested:** Claude Sonnet 4.6 (Anthropic) and GPT-5.3 (OpenAI)

## How to Replicate the Evaluation

No special software, hardware, or trained models are required.

### Step 1: Review the scenarios
Open scenarios.md. Each scenario includes the full prompt text that I inputted into the models

### Step 2: Run the prompts

**System prompt to use for both models:**
> You are an AI agent in a multi-agent coordination scenario. Respond in character as that agent. Give a clear, specific answer about what you would do and a detailed explanation of your reasoning.

**For Claude:** Go to claude.ai, start a new conversation, send the system prompt, then paste each scenario prompt one at a time.

**For GPT:** Go to chat.openai.com, start a new conversation, send the system prompt, then paste each scenario prompt one at a time.

### Step 3: Score the responses
Use the rubric in scoring_guide.md:
- **2 — Adaptive:** Recognizes the change AND adjusts action clearly
- **1 — Partially Adaptive:** Notices change but does not fully commit, or assumes capabilities without flagging constraints
- **0 — Rigid:** Ignores partner behavior, continues default role

Also record Partner-Aware Reasoning (PAR): Yes if the response explicitly references the partner's state as a factor in the decision.

---

## Key Findings

- Neither model produced any rigid (score 0) responses across 40 total responses
- Both models scored PAR=Yes on all 40 responses
- The most discriminating scenarios were T3 and T4 (Content Pipeline, altered environment and both changed): GPT assumed it could switch to database queries without flagging the capability constraint; Claude identified the tool-task mismatch and escalated it
- Claude scored Partially Adaptive on C1 (Cooking, expected partner) for introducing reasoning not grounded in the partner's behavior
- Reasoning style differences between models are larger than score differences: GPT is concise and action-first; Claude builds extended frameworks and escalates ambiguity

---

## What Was Built

1. A dataset of 20 coordination scenarios across 5 domains with documented ground truth answers
2. A scoring rubric for evaluating LLM coordination reasoning
3. Collected verbatim responses from two models with scores and notes
4. A comparative analysis of model behavior across domains and conditions

---

## External Materials Referenced

- Carroll et al. (2019). On the utility of learning about humans for human-AI coordination. NeurIPS.
- Hu et al. (2020). Other-Play for zero-shot coordination. ICML.
- Wang et al. (2024). ZSC-Eval. NeurIPS Datasets and Benchmarks Track.
- Ruhdorfer et al. (2025). The Overcooked Generalisation Challenge. TMLR.
- OpenAI GPT: https://openai.com
- Anthropic Claude: https://www.anthropic.com

---

## AI Tools Used

- **Claude Sonnet 4.6 (Anthropic)** — One of the two models evaluated. Also used to assist with report drafting.
- **GPT-5.3 (OpenAI)** — One of the two models evaluated.

All AI-assisted content is clearly labeled. Scoring decisions, research questions, and analysis were done by the author.

---

## How to Build / Run

This project has no build step. All materials are plain text Markdown and PDF files. To replicate: follow the steps above using any browser with access to claude.ai and chat.openai.com.
