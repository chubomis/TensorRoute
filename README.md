# TensorRoute

An intelligent, cost-aware LLM routing engine powered by machine learning.

## Overview

TensorRoute predicts the probability that different language models can successfully answer a given prompt and selects the most efficient eligible model based on a configurable confidence threshold.

## Technology Stack

- Python 3.11
- PyTorch
- Sentence Transformers
- Ollama
- FastAPI
- Scikit-learn

## Target Models

- Qwen2.5 0.5B
- Qwen2.5 3B
- Qwen2.5 7B

## Project Status

Under active development. Initial environment and repository setup.

## Objectives

- Train a multilabel neural routing model.
- Implement confidence-based model selection.
- Benchmark accuracy and computational efficiency.
- Expose routing decisions through a REST API.
- Provide reproducible experimental results.
