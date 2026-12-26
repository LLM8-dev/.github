# LLM8

A knowledge-driven path to a small LLM, trained from scratch with a
hand-written trainer. The trainer is language- and domain-agnostic: it learns
from any plain-text corpus, with Rust source code as the bundled
demonstration target and `cargo check` as its optional compile gate.

LLM8 is a training and knowledge-tooling group: it ships no services, no
fleet binaries, and no infrastructure. Its repositories are libraries, CLIs,
and corpus scripts that compose by git tag.

## What this organization ships

| Repository | Role |
|---|---|
| `llm8` | Group root: docs, operating rules, and the group Makefile |
| `llm8-cuda` | Hand-written CUDA kernels and device wrapper for the trainer |
| `llm8-trainer` | Hand-written transformer: train, score, write; optional `cargo check` gate for generated Rust |
| `llm8-kb` | SQLite knowledge graph, CLI, prompt packs, and compile-evidence feedback |
| `llm8-corpus` | Corpus and error-index extractors (bundled Rust sample) |

## How the pieces fit

```mermaid
graph LR
    CUDA["llm8-cuda<br/>kernels + device"] -->|"tag v1.0.0"| TR["llm8-trainer<br/>train / score / write"]
    CORP["llm8-corpus<br/>extractors"] -->|"data/*.txt"| TR
    CORP -->|"seeds/error_codes.yaml"| KB["llm8-kb<br/>graph + CLI"]
```

`llm8-trainer` pins `llm8-cuda` by git tag; the corpus extractors produce
datasets for the trainer and seed YAML for the knowledge graph. Compile
results recorded through `kb eval` feed back into the prompt packs the
trainer learns from.

## Principles

- **No ML crates in the training path**: the transformer math, tokenizer,
  optimizer, and CUDA kernels are hand-written; `cudarc` is a driver binding
  only.
- **Verification is explicit**: finite-difference gradient checks on CPU and
  GPU, kernel oracles against CPU references, and `cargo check` on generated
  code.
- **Local artifacts stay local**: corpora, checkpoints, and the SQLite graph
  are untracked build outputs.
- **Tag-pinned composition**: child repositories are independent git
  checkouts; dependencies flow by git tag, never by local path.

Licensed under Apache-2.0.
