# LFM2.5 Text Generation Demo

```yaml
project: LFM2.5 Text Generation Demo
description: >
  A simple Python example showing how to run the
  LiquidAI LFM2.5-1.2B-Instruct language model using
  Hugging Face Transformers for text generation.

requirements:
  - Python 3.9+
  - PyTorch
  - transformers

install:
  command: pip install -U transformers torch

usage:
  script_features:
    - Loads the LFM2.5-1.2B-Instruct model
    - Tokenizes a user prompt
    - Generates a streamed text response
  example_prompt: "What is C?"

notes:
  device_map: auto
  precision: bfloat16
  flash_attention: Optional (GPU dependent)

model:
  name: LiquidAI/LFM2.5-1.2B-Instruct
  type: Causal Language Model (Instruction-tuned)

footer: "Happy experimenting 🤖✨"
