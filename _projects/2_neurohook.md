---
layout: page
title: NeuroHook
description: Does a brain-encoding model predict whether a short video hooks its viewers?
img: assets/img/projects/neurohook.png
importance: 2
category: machine learning
---

<style>
  a.btn-outline-primary:hover,
  a.btn-outline-primary:focus {
    color: var(--global-hover-text-color);
    text-decoration: none;
  }
</style>

**Predicted brain responses as a signal for video engagement.** NeuroHook tests whether Meta's TRIBE v2, a model that predicts human fMRI responses to video, carries information about how well a short video holds attention, and turns the result into a scoring API, a public demo and an MCP server for AI agents.

<a href="https://github.com/emeelkaa/neurohook" class="btn btn-outline-primary" role="button">Code on GitHub</a>
<a href="https://huggingface.co/spaces/emeelkaa/neurohook" class="btn btn-outline-primary" role="button">Try the demo</a>

#### Results

On 200 Snapchat Spotlight videos, TRIBE v2's predicted brain response adds significant predictive signal beyond content features:

| Model                            | Spearman ρ with ECR |
| -------------------------------- | ------------------- |
| Content (CLIP + simple features) | 0.327 ± 0.042       |
| Brain only                       | 0.195 ± 0.026       |
| **Content + brain**              | **0.387 ± 0.031**   |
| Chance (shuffled labels)         | −0.032 ± 0.080      |

Mean ± SD over 20 repeats of 5-fold cross-validation. The gain from brain features beat all 30 shuffled-feature controls (permutation p = 0.032).

#### What I built

- **Data:** 200 clips from SnapUGC, balanced across engagement levels; the target is the share of viewers who keep watching past the first 5 seconds.
- **Features:** TRIBE v2 predicted cortical responses (20,484 points per second) and CLIP image embeddings, compressed with PCA inside each cross-validation fold.
- **Statistics:** repeated cross-validation, a shuffled-label baseline and a permutation test.
- **Product:** a Gradio scoring API with per-second weak spots, a Hugging Face Space (content-only mode) and a TypeScript MCP server that lets an AI agent score a video and suggest edits.

**Stack:** PyTorch · scikit-learn · Gradio · Hugging Face Spaces · TypeScript (MCP)
