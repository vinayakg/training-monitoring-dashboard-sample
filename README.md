# Ouro-Spec Training Metrics Dashboard

A real-time Plotly-based dashboard for monitoring adaptive-recurrence language model training. The dashboard reads training telemetry from two sources — a **log file** (append-only text) and a **stats.json** (overwritten each step) — and renders 12+ interactive charts at 3-second polling intervals.

This document defines the **data contracts** between the training script and the dashboard, so any team member can plug their own training run into the same visualization infrastructure.

---

## Quick Start

```bash
# 1. Start your training script (it writes log + stats.json to CWD)
python new-fourier-test.py fourier

# 2. In a separate terminal, serve the working directory
cd /path/to/training/output
python -m http.server 8000

# 3. Open dashboard
open http://localhost:8000/dashboard.html
```

The dashboard auto-polls every 3 seconds. No build step, no dependencies beyond a browser.

---

## Architecture Overview

```
Training Script                    Dashboard (browser)
┌──────────────┐                  ┌──────────────────┐
│              │  append each     │                  │
│  log file    │─── step ────────▶│  parseLog()      │
│  (.txt)      │  (primary data)  │  regex parsing   │
│              │                  │                  │
├──────────────┤                  ├──────────────────┤
│              │  overwrite each  │                  │
│  stats.json  │─── step ────────▶│  fetchAll()      │
│  (latest)    │  (snapshot data) │  JSON.parse      │
└──────────────┘                  └──────────────────┘
```

**The log file is the primary data source.** The dashboard parses the entire log on every poll, extracting time-series data from structured log lines. `stats.json` provides supplementary real-time state (like deadband status) that is impractical to encode in a log line.

---

## Data Source 1: The Log File

### Configuration

The dashboard reads log files listed in the `LOG_FILES` array (line ~818 in `dashboard.html`):

```javascript
const LOG_FILES = [
    { name: "Live Run", url: "log_fourier_adaptive_10kRun_5kchange.txt", isLive: true, color: "#3b82f6", isAdaptive: true },
    // Add comparison runs (uncomment or add):
    // { name: "Baseline", url: "baseline_logs.txt", isLive: false, color: "#71717a", isAdaptive: false },
];
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display label in legend |
| `url` | string | Filename relative to the HTTP server root |
| `isLive` | boolean | If `true`, this is the active run (gets special styling, HUD updates, generation parsing) |
| `isAdaptive` | boolean | If `true`, enables adaptive-recurrence chart panels (gate health, heatmaps, etc.) |
| `color` | string | Hex color for the loss curve |

**Only one file should have `isLive: true`.** Multiple files can be listed for comparison, with `isLive: false` entries rendered as dotted overlay lines.

### Log Line Formats

The dashboard recognizes two STEP line formats and several diagnostic line formats. Your training script must write lines matching these patterns.

#### Format A: Full Adaptive (post-controller activation)

This is the primary format. The dashboard regex is:

```
/STEP:\s*(\d+)\s*(\[AUDIT\])?\s*\|\s*TOT:\s*([\d\.]+)\s*\|\s*LM:\s*([\d\.]+)\s*\|\s*PONDER:\s*([\d\.]+).*?\|\s*LR:\s*([\d\.e\-\+]+)\s*\|\s*GRAD:\s*([\d\.]+).*?\|\s*λ_p:\s*([\d\.e\-\+]+)(?:\[DB\])?\s*\|\s*CTRL_ERR:\s*([\d\.\+\-]+)\s*\|\s*P_NR:\s*([\d\.]+)%/
```

**Example line:**
```
STEP: 2388 | TOT: 4.1034 | LM: 4.0886 | PONDER: 0.014724 (RAW: 0.021008, RWD: 0.006284) | LR: 2.7453e-04 | GRAD: 3.1992 | λ_p: 9.02e-03 | CTRL_ERR: +0.244 | P_NR: 0.0% | BATON: 0.495 (lam=0.493) | PL/LM: 0.36% | AVGS: exec=3.75, k=1.54, gap=2.21 | dt: 24839.62ms | tok/sec: 329.15
```

**Captured groups:**

| Group | Field | Description | Dashboard Usage |
|-------|-------|-------------|-----------------|
| 1 | step | Training step number | X-axis for all charts |
| 2 | audit_flag | `[AUDIT]` or empty | Routes ΔCE to policy vs audit scatter |
| 3 | tot | Total loss | Main loss curve Y-axis |
| 4 | lm | Language model loss | HUD snapshot |
| 5 | ponder | Net ponder penalty | Ponder vs Coupon chart |
| 6 | lr | Learning rate | Baton & LR dual-axis chart |
| 7 | grad | Gradient norm | Gradient chart |
| 8 | lambda_p | Compute price | Lambda Price chart (log scale) |
| 9 | ctrl_err | Controller error (avg_k - target) | Controller Error chart |
| 10 | p_nr | Absorbing-state proximity (%) | Stored in adaptiveState |

**Additionally parsed from the same line (separate regexes):**
- `BATON: 0.495` — Baton magnitude ratio → Baton chart

#### Format B: Legacy/Warmup (pre-controller)

Fallback format for early training steps (before λ_p controller activates):

```
/STEP:\s*(\d+)\s*\|\s*TOT:\s*([\d\.]+)\s*\|\s*LM:\s*([\d\.]+)\s*\|\s*PONDER:\s*([\d\.]+).*?\|\s*LR:\s*([\d\.e\-\+]+)\s*\|\s*GRAD:\s*([\d\.]+)/
```

**Example line:**
```
STEP: 0 | TOT: 10.9131 | LM: 10.9131 | PONDER: 0.000000 (RWD: 0.000000) | LR: 0.0000e+00 | GRAD: 76.8987 | BATON: 0.500 (lam=0.500) | PL/LM: 0.00% | AVGS: exec=2.00, k=1.95, gap=0.05 | dt: 12496.91ms | tok/sec: 654.24
```

Missing fields (λ_p, CTRL_ERR, P_NR) default to 0.

#### Layer Diagnostics (every 10 steps)

```
/L(\d+):\s*k_exec=(\d+),\s*expected_k=([\d\.]+).*?p_mu=([\d\.]+).*?d_rel=([\d\.]+).*?(?:Δh|h_dif)=([\d\.\-]+).*?(?:Δp|p_dif)=([\d\.\-]+)/
```

**Example line:**
```
 L3: k_exec=4, expected_k=1.72, s_fin=0.044 | tok: avg=4.00, p95=4.00 | tail: ≥2:100.00%, ≥3:100.00%, ≥4:100.00% | ent=0.5769 | p_mu=0.43, p_std=0.022, d_rel=0.181 | Δh=0.112, Δp=0.04 | ponder=0.241, λ_p=9.03e-03
```

**Captured groups:**

| Group | Field | Dashboard Usage |
|-------|-------|-----------------|
| 1 | layer_index (0-7) | Selects which layer's array to populate |
| 2 | k_exec | Heatmap (discrete execution depth) |
| 3 | expected_k | Heatmap (soft expected depth) |
| 4 | p_mu | Gate Health chart (per-layer lines) |
| 5 | d_rel | Delta chart (per-layer lines) |
| 6 | Δh | Recurrence Effect chart |
| 7 | Δp | Stored in adaptiveState |

**Tail fractions** are also parsed from the same line:
```
/tail:\s*≥2:(\d+)%.*?≥3:(\d+)%.*?≥4:(\d+)%/
```

#### Recurrence Quality (every step with credit)

```
/RECURRENCE QUALITY:\s*ΔCE=([\d\.\-]+)\s*\|\s*ΔH=([\d\.\-]+)\s*\|\s*COUPON:\s*([\d\.\-]+)/
```

**Example line:**
```
  RECURRENCE QUALITY: ΔCE=0.006213 | ΔH=0.0174 | COUPON: 0.012425 [ECONOMIC WIN]
```

Routes to:
- **Entropy (Policy vs Audit)** scatter chart — ΔCE values separated by whether the preceding STEP line had `[AUDIT]`
- **Ponder vs Coupon** chart — coupon credits time series
- **HUD** — latest coupon value

#### Generation Blocks

```
==================== GENERATION STEP 500 ====================
[P] <prompt text>
[G] <generated text>
==============================================================
```

Parsed and shown in the sidebar's "Samples" accordion.

---

## Data Source 2: stats.json

Written by the training script **every step**, overwriting the previous contents. The dashboard fetches it on each 3-second poll for real-time state that supplements the log file.

### Schema

```json
{
    "step": 2400,
    "lm_loss": 4.1853,
    "total_ponder": 0.021228,
    "delta_ce": 0.005627,
    "delta_h": 0.0298,
    "deadband_active": false,
    "deadband_steps_since_trigger": 0,
    "layers": [
        {
            "k": 1.29,
            "ent": 0.7122,
            "p_loss": 0.097,
            "k_exec": 3,
            "s_final": 0.012,
            "p_mean": 0.24,
            "p_min": 0.23,
            "p_max": 0.25,
            "p_std": 0.007,
            "d_rel": 0.337,
            "ponder_signal": 0.097,
            "exec_frac": 1.0,
            "combined_ponder": 0.097,
            "avg_exec_token": 3.0,
            "p95_exec_token": 3.0,
            "wasted_compute": 0.0,
            "frac_ge2": 1.0,
            "frac_ge3": 1.0,
            "frac_ge4": 0.0,
            "hard_exec_pred_avg": 3.0,
            "hard_exec_pred_p95": 3.0,
            "h_diff": 0.218,
            "p_diff": -0.01,
            "p_near_clamp": 0.0,
            "baton_rat": 0.495,
            "lam_mu": 0.493
        }
    ]
}
```

### Fields Used by the Dashboard

| Field | Type | Purpose |
|-------|------|---------|
| `deadband_active` | bool | Shows `[DB +N]` suffix on λ_p HUD value |
| `deadband_steps_since_trigger` | int | Count shown in deadband indicator |
| `layers[0].lam_mu` | float | During deadband, the log writes λ_p=0 (frozen), so dashboard uses this as the actual frozen price |

**All other fields** in stats.json are available for custom extensions but are not currently consumed by the dashboard — the log file is the authoritative data source for charts.

### Writing stats.json from Your Training Script

```python
import json

# After each training step:
serializable_stats = []
for s in per_layer_stats:
    s_clean = {
        k: v.item() if isinstance(v, torch.Tensor) else v
        for k, v in s.items()
        if k != 'h_1'  # Exclude non-serializable tensors
    }
    serializable_stats.append(s_clean)

with open("stats.json", "w") as f:
    json.dump({
        "step": step,
        "lm_loss": lm_loss.detach().item(),
        "total_ponder": total_ponder_loss.detach().item(),
        "delta_ce": delta_ce_value,
        "delta_h": delta_h_value,
        "deadband_active": is_deadband_active,
        "deadband_steps_since_trigger": steps_since_trigger,
        "layers": serializable_stats
    }, f)
```

**Critical:** Always `.detach().item()` tensors before serialization. Dumping tensors that are part of the computation graph will cause memory leaks (the graph reference keeps the entire backward pass alive).

---

## Dashboard Charts Reference

The dashboard renders these panels, all fed from the parsed log data:

| # | Panel | Data Source | Key Metric |
|---|-------|-------------|------------|
| 1 | Training Loss Landscape | STEP line → `TOT` | Total loss over time (supports multi-run overlay) |
| 2 | λ_p (Compute Price) | STEP line → `λ_p` | Log-scale compute price evolution |
| 3 | Avg Depth (Policy vs Target) | Layer lines → `expected_k` | Mean depth across layers vs TARGET_K=1.30 |
| 4 | Gate Health (p_k) | Layer lines → `p_mu` | Per-layer gate probability (8 colored lines) |
| 5 | Controller Error | STEP line → `CTRL_ERR` | Deviation from target depth |
| 6 | Entropy (Policy vs Audit) | `RECURRENCE QUALITY` → `ΔCE` | Scatter: blue=policy, orange=audit |
| 7 | Ponder vs Coupon | STEP→`PONDER` + `RECURRENCE QUALITY`→`COUPON` | Area chart with configurable EMA (100/250/500) |
| 8 | Recurrence Map | Layer lines → `k_exec` | Heatmap: layers (Y) vs steps (X), colored by depth |
| 9 | Delta (d_rel) | Layer lines → `d_rel` | Per-layer relative update magnitude |
| 10 | Recurrence Effect (Δh) | Layer lines → `Δh` | Per-layer hidden state change |
| 11 | Baton & LR | STEP→`BATON` + `LR` | Dual-axis: baton magnitude + learning rate |
| 12 | Gradient Norm | STEP line → `GRAD` | Gradient norm with fill |
| 13 | Tail Distribution | Layer lines → `tail: ≥2/≥3/≥4` | Fraction of tokens reaching depth ≥N |

### HUD Sidebar Values

| HUD Element | Source |
|-------------|--------|
| Step | Latest step from log |
| Avg K | Mean of `expected_k` across 8 layers (latest) |
| Ponder | Latest `PONDER` value from STEP line |
| Baton | Latest `BATON` value |
| Grad | Latest `GRAD` value |
| λ_p | Latest `λ_p` (or frozen price from stats.json during deadband) |
| Coupon | Latest `COUPON` from RECURRENCE QUALITY line |

---

## Adapting for Your Training Run

### Minimal Integration (loss curve only)

If your script doesn't use adaptive recurrence, you only need STEP lines matching Format B:

```python
log_line = f"STEP: {step} | TOT: {total_loss:.4f} | LM: {lm_loss:.4f} | PONDER: 0.000000 (RWD: 0.000000) | LR: {lr:.4e} | GRAD: {grad_norm:.4f}"
```

Set `isAdaptive: false` in `LOG_FILES` — the adaptive panels will remain empty.

### Full Integration (all charts)

1. **STEP line** — write Format A with all fields
2. **Layer lines** — write every N steps (default: 10) matching the `RE_LAYER` regex
3. **RECURRENCE QUALITY** — write after STEP line when credit is computed
4. **stats.json** — write each step with the schema above

### Adding Your Run as a Comparison

Edit `LOG_FILES` in `dashboard.html`:

```javascript
const LOG_FILES = [
    { name: "Alice (Fourier)", url: "log_alice_fourier.txt", isLive: true, color: "#3b82f6", isAdaptive: true },
    { name: "Bob (Baseline)", url: "log_bob_baseline.txt", isLive: false, color: "#ef4444", isAdaptive: false },
    { name: "Carol (MoE)", url: "log_carol_moe.txt", isLive: false, color: "#10b981", isAdaptive: true },
];
```

The `isLive: true` run drives the HUD, adaptive panels, and generation samples. Other runs appear as overlaid loss curves on the main chart.

---

## Best Practices for Team Use

### Log File Conventions

1. **One STEP line per training step.** The dashboard uses step count for the X-axis, not wall-clock time.

2. **Pipe-delimited fields.** The regex relies on `|` as the field separator. Use the exact format strings shown above — extra whitespace is fine, missing fields break parsing.

3. **Layer lines must start with ` L{i}:`** (space + L + digit + colon). The leading space distinguishes them from STEP lines.

4. **RECURRENCE QUALITY must appear on its own line**, immediately after the STEP line it belongs to. The dashboard assigns it to the most recently parsed step.

5. **Append-only writes.** The dashboard re-parses the entire file on each poll. Never truncate or rotate the log mid-run. For long runs (>50k steps), performance remains acceptable — the parser is O(n) with simple regex.

6. **Use a descriptive filename** that encodes your experiment: `log_{username}_{experiment}_{config}.txt`.

### stats.json Conventions

1. **Overwrite atomically** (Python's `open("stats.json", "w")` is fine for single-writer). Don't append.

2. **Exclude non-serializable data.** Filter out tensor references, model states, and large arrays before `json.dump`. The `h_1` key (hidden state tensor) is explicitly excluded in the reference implementation.

3. **Keep it small.** stats.json is fetched every 3 seconds. The reference schema is ~2KB. Don't dump full attention maps or per-token distributions.

4. **Failure is silent.** The dashboard wraps stats.json fetch in a try/catch — if the file doesn't exist or is mid-write, the dashboard continues with log data alone. Don't worry about race conditions.

### Scaling to Multiple Concurrent Runs

Each team member should run their own HTTP server from their training output directory:

```bash
# Alice (port 8000)
cd /data/alice/run_001 && python -m http.server 8000

# Bob (port 8001)
cd /data/bob/run_042 && python -m http.server 8001
```

Each instance of `dashboard.html` is self-contained. Copy it to each output directory, or serve a shared copy and modify `LOG_FILES` URLs to point to the correct server:

```javascript
// Cross-origin comparison (requires CORS headers or same-origin server)
const LOG_FILES = [
    { name: "Alice", url: "http://gpu-node:8000/log_alice.txt", isLive: true, color: "#3b82f6", isAdaptive: true },
    { name: "Bob", url: "http://gpu-node:8001/log_bob.txt", isLive: false, color: "#ef4444", isAdaptive: false },
];
```

### Dashboard Features

- **Theme toggle** — dark/light mode (button in header)
- **Step filters** — `All`, `1200+` (post-controller), `L250` (last 250 steps)
- **EMA smoothing** — Raw/10/50 for loss curves; 100/250/500 for Ponder vs Coupon
- **Zoom preservation** — user zoom state is preserved across 3-second auto-refreshes (`uirevision: 'true'`)
- **Shift controls** — `<` / `>` buttons shift the live run on the X-axis for manual alignment with comparison runs

---

## Metric Glossary

### Step-level Metrics

| Metric | Field | Range | What It Tells You |
|--------|-------|-------|-------------------|
| **TOT** | Total loss | 0-11+ | Combined LM + ponder loss. Primary optimization target. |
| **LM** | Language model loss | 0-11+ | Cross-entropy loss on next-token prediction. |
| **PONDER** | Net ponder penalty | 0+ | Cost of extra compute after coupon discount. `relu(raw - η * credit)`. |
| **RAW** | Raw ponder cost | 0+ | Total ponder cost before economic credit. |
| **RWD** | Reward / coupon | 0+ | Economic credit for useful recurrence = `2 * relu(CE_pass1 - CE_passK)`. |
| **LR** | Learning rate | 0 - 3e-4 | Current LR from schedule (warmup → cosine decay). |
| **GRAD** | Gradient norm | 0+ | Global gradient norm (after clipping to 1.0). |
| **λ_p** | Compute price | 0+ | Dual-ascent variable. Higher = more expensive to recurse. |
| **CTRL_ERR** | Controller error | -1 to +3 | `avg_depth - 1.30`. Positive = model is over-thinking. |
| **P_NR** | Absorbing proximity | 0-100% | Fraction of gate values near minimum clamp (near-dead gates). |
| **BATON** | State injection ratio | 0-1 | `||λ_e * h_{t-1}|| / ||embed_t||`. How much prior-token info leaks forward. |
| **PL/LM** | Ponder/LM ratio | 0-100% | Ponder penalty as % of LM loss. Health indicator — should stay <5%. |

### Per-Layer Metrics (every 10 steps)

| Metric | Field | What It Tells You |
|--------|-------|-------------------|
| **k_exec** | Discrete depth | Actual max passes executed (1-4). |
| **expected_k** | Soft depth | Differentiable expected depth (continuous, 1.0-4.0). |
| **s_fin** | Final survival | Survival probability after all passes. Near 0 = clean halting. |
| **p_mu** | Gate probability | Mean continue probability at pass 1. High = wants to recurse. |
| **p_std** | Gate variance | Spread of gate values across tokens. Low = uniform behavior. |
| **d_rel** | Relative update | `||Δh|| / ||h||` — how much each pass changes the hidden state. |
| **Δh** | Hidden state change | Mean gated update magnitude. Should be >0 if recurrence is useful. |
| **Δp** | Gate shift | `p_pass2 - p_pass1`. Positive = later passes want to continue more. |
| **tail ≥N** | Execution tail | % of tokens that executed ≥N passes. Shows compute distribution. |
| **ent** | Entropy | Mean entropy of ContinueHead's adaptive features. |
| **s_trace** | Survival trajectory | `[1.00, 0.42, 0.19, 0.09]` — survival probability at each pass. |

### Recurrence Quality (economic metrics)

| Metric | Description |
|--------|-------------|
| **ΔCE** | `CE_pass1 - CE_passK`. Positive = recurrence improved prediction. |
| **ΔH** | Hidden state divergence between pass-1 and pass-K outputs. |
| **COUPON** | `2 * relu(ΔCE)`. Economic credit applied against ponder cost. |
| **[ECONOMIC WIN]** | ΔCE > 0 on a policy step — recurrence paid for itself. |
| **[TAX ONLY]** | ΔCE ≤ 0 — recurrence didn't help, full ponder cost applies. |
| **[AUDIT-POS/NEG]** | Same classification on forced k=2 counterfactual steps. |

---

## Sample Data

### Early Training (Step 0, warmup phase)

```
INIT | PARAMS: 136500745 | K: 1536
STEP: 0 | TOT: 10.9131 | LM: 10.9131 | PONDER: 0.000000 (RWD: 0.000000) | LR: 0.0000e+00 | GRAD: 76.8987 | BATON: 0.500 (lam=0.500) | PL/LM: 0.00% | AVGS: exec=2.00, k=1.95, gap=0.05 | dt: 12496.91ms | tok/sec: 654.24
 L0: k_exec=2, expected_k=1.95, s_fin=0.000 | tok: avg=2.00, p95=2.00 | tail: ≥2:100%, ≥3:0%, ≥4:0% | ent=0.8393 | p_mu=0.95, p_std=0.475, d_rel=0.131 | Δh=0.374, Δp=-0.95 | ponder=0.317, λ_p=0.00e+00
  L0 s_trace: [1.00, 0.95]
```

### Mid Training (Step 2390, controller active)

```
STEP: 2390 | TOT: 3.9235 | LM: 3.9199 | PONDER: 0.003680 (RAW: 0.021066, RWD: 0.017386) | LR: 2.7448e-04 | GRAD: 2.7922 | λ_p: 9.04e-03 | CTRL_ERR: +0.244 | P_NR: 0.0% | BATON: 0.495 (lam=0.493) | PL/LM: 0.09% | AVGS: exec=3.75, k=1.54, gap=2.21 | dt: 25411.52ms | tok/sec: 321.74
 L0: k_exec=3, expected_k=1.29, s_fin=0.012 | tok: avg=3.00, p95=3.00 | tail: ≥2:100.00%, ≥3:100.00%, ≥4:0.00% | ent=0.7153 | p_mu=0.24, p_std=0.007, d_rel=0.332 | Δh=0.215, Δp=-0.01 | ponder=0.097, λ_p=9.03e-03
 L5: k_exec=4, expected_k=1.84, s_fin=0.072 | tok: avg=4.00, p95=4.00 | tail: ≥2:100.00%, ≥3:100.00%, ≥4:100.00% | ent=0.3838 | p_mu=0.46, p_std=0.038, d_rel=0.202 | Δh=0.127, Δp=0.08 | ponder=0.279, λ_p=9.03e-03
  RECURRENCE QUALITY: ΔCE=0.008693 | ΔH=0.0275 | COUPON: 0.017386 [ECONOMIC WIN]
```

### Sample stats.json

```json
{
    "step": 2390,
    "lm_loss": 3.9199,
    "total_ponder": 0.021066,
    "delta_ce": 0.008693,
    "delta_h": 0.0275,
    "deadband_active": false,
    "deadband_steps_since_trigger": 0,
    "layers": [
        {
            "k": 1.29,
            "ent": 0.7153,
            "p_loss": 0.097,
            "k_exec": 3,
            "s_final": 0.012,
            "p_mean": 0.24,
            "p_min": 0.23,
            "p_max": 0.25,
            "p_std": 0.007,
            "d_rel": 0.332,
            "h_diff": 0.218,
            "p_diff": -0.01,
            "p_near_clamp": 0.0,
            "avg_exec_token": 3.0,
            "p95_exec_token": 3.0,
            "frac_ge2": 1.0,
            "frac_ge3": 1.0,
            "frac_ge4": 0.0,
            "baton_rat": 0.495,
            "lam_mu": 0.493
        }
    ]
}
```

---

## Extending the Dashboard

### Adding a New Chart

1. **Add a `<div>` container** in the HTML body:
```html
<div class="panel">
    <div class="panel-header"><span class="panel-title">My New Metric</span></div>
    <div class="plot-container" id="myNewPlot"></div>
</div>
```

2. **Parse the metric** in `parseLog()` — add a regex and push values to `adaptiveState`:
```javascript
// In adaptiveState initialization:
adaptiveState.myMetric = [];

// In the parsing loop:
const myMatch = /MY_METRIC:\s*([\d\.]+)/.exec(line);
if (myMatch) adaptiveState.myMetric.push(parseFloat(myMatch[1]));
```

3. **Render the chart** in `renderPlots()`:
```javascript
const myTrace = {
    x: steps,
    y: adaptiveState.myMetric.slice(startIdx),
    name: 'My Metric',
    line: { color: T.cyan, width: 1.5 }
};
safeReact('myNewPlot', [myTrace], getLayout(), { displayModeBar: false });
```

### Key Helper Functions

| Function | Purpose |
|----------|---------|
| `safeReact(id, traces, layout, config)` | Plotly.react wrapper that preserves user zoom state |
| `calculateEMA(data, window)` | Exponential moving average (used for loss smoothing) |
| `computeEMA(data, windowSize)` | Same EMA (used for Ponder vs Coupon chart) |
| `getSliceStart(steps)` | Returns start index based on active step filter (All/1200+/L250) |
| `getThemeColors()` | Returns current theme's color palette for chart styling |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Dashboard shows "WAITING..." | Log file not found | Verify `LOG_FILES[0].url` matches your actual log filename |
| Charts load but don't update | HTTP server not running | Run `python -m http.server 8000` from the directory containing the log |
| λ_p shows 0 during deadband | Expected behavior | stats.json provides the frozen price; dashboard handles this automatically |
| CORS errors in console | Fetching files from different origin | Serve all files from the same HTTP server |
| Heatmap is blank | No layer diagnostics written | Ensure your script writes `L{i}:` lines every 10 steps |
| Comparison run not visible | Legend toggle | Click the run name in the header to toggle visibility |
