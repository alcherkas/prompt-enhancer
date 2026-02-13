# Prompt Enhancer

A .NET 10 CLI tool that sends your prompt to **every available Copilot model in parallel**, then **optimizes the prompt** through iterative self-improvement, and uses a primary LLM judge with a secondary cross-check to detect potential ranking bias.

## Prerequisites

- .NET 10 SDK
- GitHub Copilot CLI installed and authenticated (`copilot auth login`)

## Quick Start

```bash
dotnet run -- --file=test-prompt.txt

# Max params example
dotnet run -- --file=test-prompt.txt --judge-primary=gpt-5.2 --judge-secondary=claude-opus-4.5 --crosscheck-top=5 --concurrency=8 --rounds=4

# Run with a models config file (one model ID per line)
dotnet run -- --file=test-prompt.txt --models-file=models.txt
```

## How It Works

### Phase 1 — Baseline
Runs the original prompt through all available Copilot models in parallel. The judge scores each response.

### Phase 2 — Self-Optimization
Each model receives its own response and rewrites the prompt to improve it. The rewritten prompt is re-run on the same model. This repeats for N rounds (default: 2). Each model optimizes independently, producing its own prompt variant.

### Phase 3 — Cross-Model Evaluation
Every optimized prompt variant (plus the original as baseline) is run through **all** models. The primary judge scores every response. Then the top variants are cross-checked by a secondary judge on a smaller sample to detect bias. The winning prompt is still selected by the **highest primary average score**.

### Output
- Ranked scoreboard of all prompt variants by average score
- Secondary judge cross-check table for top variants
- Warning when primary and secondary rankings diverge
- Per-model score breakdown for the winner
- The winning optimized prompt text
- Best execution result with the winning prompt

## CLI Options

| Flag                       | Description                                            | Default             |
|----------------------------|--------------------------------------------------------|---------------------|
| `--judge-primary=<model>`  | Primary judge model used for all scoring               | `gpt-5.2`           |
| `--judge-secondary=<model>`| Secondary judge model for cross-check sample           | `claude-opus-4.5`   |
| `--crosscheck-top=<n>`     | Number of top variants to cross-check                  | `3`                 |
| `--no-crosscheck`          | Disable secondary cross-check                          | off                 |
| `--judge=<model>`          | Backward-compatible alias for `--judge-primary`        | —                   |
| `--concurrency=<n>`        | Max parallel model sessions                            | auto (all selected) |
| `--rounds=<n>`             | Optimization rounds per model                          | `2`                 |
| `--file=<path>`            | Read prompt from a file                                | —                   |
| `--models-file=<path>`     | Read execution model IDs from a newline text file      | —                   |
| `--skip-optimize`          | Run Phase 1 only (no optimization)                     | off                 |

## Models Config File

Use `--models-file=<path>` to run only a selected subset of discovered models.

- File format: plain text, one model ID per line
- Empty lines are ignored
- Duplicate model IDs are de-duplicated (case-insensitive)
- Unknown model IDs are warned and skipped
- Judge models are still controlled by `--judge-primary`, `--judge-secondary`, or `--judge`

Example `models.txt`:

```txt
gpt-5.1-codex-max
claude-haiku-4.5
gemini-3-pro-preview
claude-sonnet-4.5
gpt-4.1
```

## Architecture

Small diagrams below show the full flow and each phase.

### Overview

```mermaid
flowchart LR
    A[Input Prompt] --> B[Phase 1 Baseline]
    B --> C[Phase 2 Self-Optimization]
    C --> D[Phase 3 Cross-Evaluation]
    D --> E[Winning Prompt + Best Result]
```

### Phase 1 - Baseline

```mermaid
flowchart LR
    A[Original Prompt] --> B[Run on N Copilot Models in Parallel]
    B --> C[Collect Responses]
    C --> D[Judge Scores Baseline Outputs]
```

### Phase 2 - Self-Optimization

```mermaid
flowchart LR
    A[Per-Model Response] --> B[Rewrite Prompt]
    B --> C[Re-run on Same Model]
    C --> D{Rounds Complete?}
    D -- No --> B
    D -- Yes --> E[Store Optimized Variant]
```

### Phase 3 - Cross-Model Evaluation

```mermaid
flowchart LR
    A[All Variants + Original] --> B[Run Each Variant on N Models]
    B --> C[Primary Judge Scores All Outputs]
    C --> D[Compute Primary Average per Variant]
    D --> E[Select Highest Primary Winner]
    D --> F[Secondary Judge Cross-Checks Top Variants]
    F --> G[Warn on Ranking Drift]
```
