---
title: "Guide"
description: "How to use Burin: installation, tensor inventory, checkpoint comparison, recorded edits and verification. Outline; coming soon."
summary: "Inspection, comparison and documented modification of model checkpoints."
lede: "The guide describes how to inspect a checkpoint, compare it with a second checkpoint and record each modification."
outlineTitle: "Planned chapters"
outline:
  - id: installation
    title: "Installation"
    text: "Install a released version and add the optional tensor libraries only if they are required."
  - id: first-inspection
    title: "A first inspection"
    text: "Examine the tensors in a small synthetic `safetensors` file and record their shapes, dtypes and statistics."
  - id: inventory
    title: "Tensor inventory"
    text: "Use lazy loading to determine the shape, dtype and summary statistics of each tensor without loading the entire model into memory."
  - id: comparison
    title: "Comparing checkpoints"
    text: "Compare two checkpoints of the same architecture layer by layer, for example a base model and its fine-tuned counterpart from [Affinage](https://fonderie-dev.github.io/fonderie-affinage/)."
  - id: edits
    title: "Targeted edits"
    text: "Rescale, zero, replace or merge tensors. Write each result to a new checkpoint and leave the original unchanged."
  - id: change-log
    title: "The change log"
    text: "Review the input and output checksums recorded for each edit and use the log to reverse the edit."
  - id: verification
    title: "Verifying an edited checkpoint"
    text: "Verify that the modified checkpoint loads with the expected tensor shapes before evaluation in [Essai](https://fonderie-dev.github.io/fonderie-essai/)."
  - id: safe-loading
    title: "Safe loading"
    text: "Examine why Burin reads only `safetensors` and does not open pickle-based checkpoints. See [safe loading](https://fonderie-dev.github.io/website/methode/#safe-loading)."
---

## Available now: install from source

A release is not yet available. To install and test the current scaffold,
clone the repository and run the following commands.

```sh
git clone https://github.com/fonderie-dev/fonderie-burin.git
cd fonderie-burin
python -m pip install -e ".[dev]"
python -m pytest
```

The tests use small synthetic tensors and require neither a GPU nor downloads.
