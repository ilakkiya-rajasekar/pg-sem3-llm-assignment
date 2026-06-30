# LLM Assignment 1A — Continued Pre-Training & Supervised Fine-Tuning

**Group 20** | Sem 3 — LLM for GenAI

## Overview

Two-stage fine-tuning of a language model on a financial domain corpus:

1. **Continued Pre-Training (CPT)** — adapts the base model to financial language using 13 corporate 10-K annual reports
2. **Supervised Fine-Tuning (SFT)** — instruction-tunes the CPT model on a curated Q&A dataset derived from the same corpus

## Files

| File | Description |
|------|-------------|
| `LLM_Assignment_Group20.ipynb` | Complete notebook — data prep, CPT, SFT, evaluation |
| `LLM_Assignment_Group20.html` | HTML export with all outputs embedded |

## Data

The model was trained on **13 financial 10-K annual reports** (plain text extracted from PDFs):

Pfizer · Google · NVIDIA · JPMorgan · Meta · Microsoft · Accenture · Morgan Stanley · EY · Uber · SanDisk · Reliance · Meta Q1

Source documents are publicly available SEC filings and company annual reports. The extracted text corpus and instruction-tuning datasets are not included in this repo due to size.

## Infrastructure

Training was run on Kubeflow on BITS cloud. See the assignment question PDF (`Assignment 1A - CPT and SFT.pdf`) for the problem statement and grading criteria.
