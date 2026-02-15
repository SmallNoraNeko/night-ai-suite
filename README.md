# Night AI Suite
Training & Inference Environments with Banner.

# Night AI Computing Suite

![Maintainer](https://img.shields.io/badge/Maintainer-Night-blue) ![Docker](https://img.shields.io/badge/Docker-Ubuntu_24.04-orange) ![Status](https://img.shields.io/badge/Status-Stable-green)

## Introduction
This repository contains standardized Docker environments optimized for High-Performance AI Computing. Maintained by **Night**.

The suite is divided into two specialized containers to ensure environment purity and stability:

| Environment | Key Technologies | Use Case |
| :--- | :--- | :--- |
| Training | Megatron-LM, Llama-Factory, Deepseek-R1 (MOE) | Pre-training & Fine-tuning Large Language Models. |
| Inference | vLLM v0.7.2, SGLang v0.4.3, TensorRT-LLM | High-throughput Model Serving & API hosting. |

---

## How to Use (Quick Start)

### Prerequisites
* Docker Engine installed.
* NVIDIA Container Toolkit (for GPU support).

### 1. Training Environment
Designed for Deepseek-R1 671B and Llama 3 training tasks.

# 1. Enter the training directory
cd training

# 2. Build the Docker image
docker build -t night-training .

# 3. Run the container
# (Add --gpus all if you have NVIDIA GPUs)
docker run --gpus all -it night-training
