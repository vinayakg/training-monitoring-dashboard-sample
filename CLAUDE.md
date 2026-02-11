# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an experimental deep learning training loop for "Ouro-Spec" — a SmolLM-class language model (~136M params) with **adaptive recurrence** (variable compute per token) and **Fourier-based embeddings**. The system trains on the PleIAs/SYNTH dataset and targets Mac M1 (MPS) hardware.

## Key Architecture

The single main file `new-fourier-test.py` contains the full training pipeline:

- **SmolLM**: 8-layer decoder (D=768, 12 heads, INT=512) with `HybridEmbeddingTorch` (Fourier) embeddings projected from 2048→768, plus a "Baton" state injection mechanism (`lambda_e` parameter shifts information from token t-1 to token t)
- **AdaptiveDecoderLayer**: Each layer runs up to Kmax=4 recurrent passes with per-token halting. A `ContinueHead` (5 adaptive features + 16 layer embedding → probability) decides whether each token continues iterating. Survival probability `s` decays multiplicatively across passes
- **Dual-Ascent Compute Controller**: λ_p (compute price) auto-adjusts via a PID-like controller targeting avg depth of 1.30. Includes asymmetric deadband mode that engages when λ_p stabilizes at high values
- **Economic Credit ("Coupon")**: Measures CE improvement from Pass-1 → Pass-K. Ponder penalty is `relu(raw_ponder - η * credit)`, rewarding compute that actually helps
- **Counterfactual Audits**: 5% of steps force k=2 to measure ΔCE without contaminating the controller

External dependencies (not in this repo): `fourier_se_decoder.py` (PFConfig, PFCodec, HybridEmbeddingTorch) and `new_fourier_test_components.py` (MultiheadLatentAttention, MoEFFN).

## Running

```bash
# Training (fourier mode with adaptive recurrence)
python new-fourier-test.py fourier

# Resume from checkpoint
python new-fourier-test.py fourier --resume latest
python new-fourier-test.py fourier --resume checkpoints/fourier_checkpoint_step_0001201.pt

# Override compute price
python new-fourier-test.py fourier --set_lambda 0.01

# Disable recurrence (ablation)
python new-fourier-test.py fourier --hard_kill
```

## Dataset

Requires `synth_local/` directory (Arrow-format HuggingFace dataset from PleIAs/SYNTH) in the working directory, script directory, or parent directory. The loader filters for English-only examples and formats them with ChatML-style tokens (`<|im_start|>`, `<|im_end|>`).

## Training Schedule (10k steps)

| Phase | Steps | Behavior |
|-------|-------|----------|
| Warmup | 0–500 | Linear LR 0→3e-4 |
| Force-2 | 0–800 | Gate forced to always continue (stabilizes recurrence) |
| Ponder starts | 1200+ | λ_p controller begins adjusting compute cost |
| Clamp off | 4000+ | Upper gate clamp (0.95) removed |
| Cosine decay | 500–10000 | LR decays from 3e-4 → 3e-5 |

## Key Files

- `new-fourier-test.py` — Complete training script (model, data, training loop, generation, checkpointing)
- `dashboard.html` — Plotly-based live dashboard, reads `stats.json` written each step
- `log_fourier_adaptive*.txt` — Training telemetry logs
- `checkpoints/` — Auto-saved every 250 steps + `{mode}_latest.pt`

## Telemetry Metrics

Key metrics in the log lines:
- `k_exec`: actual max passes executed (discrete, 1–4)
- `expected_k` (aka `k`): differentiable expected depth (soft, continuous)
- `tok_avg`/`tok_p95`: per-token execution statistics
- `p_mu`: gate probability at k=1 ("willingness to continue")
- `CTRL_ERR`: deviation from target depth (policy_avg_k - 1.30)
- `P_NR`: absorbing-state proximity (% of gate values near minimum clamp)
- `BATON`: magnitude ratio of state injection vs embeddings
- `ΔCE`/`RWD`: recurrence quality credit (CE_pass1 - CE_passK)

## Important Design Decisions

- MPS memory: aggressive `gc.collect()` every step + `torch.mps.empty_cache()` every step. Watermark ratios set to 1.0/0.9
- Auto-resume: if `checkpoints/{mode}_latest.pt` exists, training automatically resumes even without `--resume`
- Pause/resume via SIGINT: first signal pauses + saves checkpoint, second signal while paused exits
- Generation samples 3 prompts every 500 steps (after step 100) using deterministic seeded sampling
