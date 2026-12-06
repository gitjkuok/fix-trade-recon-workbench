# fix-trade-recon-workbench
a suite tool that helps you reconcile your trades
# FIX Trade Recon Workbench

A lightweight, client-side operations suite for front-to-back trading engineering and post-trade support. Built as zero-dependency, single-file HTML applications that run entirely in the browser—no backend setup, no build pipeline, and no external data transmission.

---

## Included Tools

| File | Module | Purpose |
| :--- | :--- | :--- |
| **`index.html`** | **Workbench Landing Page** | Central hub introducing the suite, front-to-back lifecycle coverage, and quick links to each utility. |
| **`recon.html`** | **FIX Trade Reconciliation Workbench** | Parse, compare, and reconcile FIX execution messages across upstream and downstream systems to surface tag-level, price, and quantity breaks. |
| **`syscap_weakestlink.html`** | **System Capacity & Weakest Link Estimator** | Model throughput (`msg/s`) across a 5-stage trading pipeline, identify bottlenecks, and estimate cascading backlog depth, clearance times, and queuing latency. |

---

## Tool Details

### 1. FIX Trade Reconciliation Workbench (`recon.html`)
Designed for rapid exception triage and boundary integrity checks across trading system handoffs:
- **FIX Tag Parsing & Diffing:** Inspect and compare FIX execution reports (`35=8`) and trade records field-by-field.
- **Break Detection:** Immediately highlight mismatches in execution quantities, prices, and key protocol tags.
- **Local-First Execution:** Sensitive trade logs and FIX drops are processed strictly in-memory inside your browser.

### 2. System Capacity & Weakest Link Estimator (`syscap_weakestlink.html`)
An analytical fluid-queue simulator for modeling throughput vs. threshold across a 5-stage front-to-back architecture:
- **5-Stage Interactive Pipeline:** Adjust `msg/s` for **Exchange → Front Office → Trade Booking → Trade Allocation → Settlement** via sliders or direct numeric inputs.
- **Piecewise Cascading Engine:** Models upstream throttling, exact peak queue depths, end-to-end clearance times, max queuing latency added, and flags **"Never Clears"** when post-burst baseline volume meets or exceeds a bottleneck's capacity.
- **Interactive Canvas Chart & Live Playback:** Visualize backlog buildup and downstream drain over time with a **Burst Ends** marker, hover tooltips, scenario presets (*Healthy Flow*, *Market Open Surge*, *Allocation Bottleneck*, *Settlement Congestion*, *Cascading Overload*), and `1x` / `5x` / `10x` playback controls.

---

## Front-to-Back Lifecycle Coverage

```text
  [01 Exchange] ──▶ [02 Front Office] ──▶ [03 Trade Booking] ──▶ [04 Trade Allocation] ──▶ [05 Settlement]
  ────────────────────────────────────────────────────────────────────────────────────────────────────────
  syscap_weakestlink.html  │  Throughput, throttling & cascading backlog clearance across all 5 layers
  recon.html               │  FIX execution consistency & break detection across system boundaries
```

---

## Quick Start

### Option 1: GitHub Pages
Enable GitHub Pages in your repository settings (**Settings → Pages → Deploy from branch `main` / root**) to serve the full suite directly:
- Landing Page: `https://gitjkuok.github.io/fix-trade-recon-workbench/`
- Recon Workbench: `https://gitjkuok.github.io/fix-trade-recon-workbench/recon.html`
- Capacity Estimator: `https://gitjkuok.github.io/fix-trade-recon-workbench/syscap_weakestlink.html`

### Option 2: Run Locally (Offline)
Clone the repository and open any `.html` file directly in a modern browser:

```bash
git clone https://github.com/gitjkuok/fix-trade-recon-workbench.git
cd fix-trade-recon-workbench
open index.html
```

---

## Design & Engineering Principles

- **Single-File & Zero-Dependency:** Each tool is self-contained (pure HTML, CSS, and vanilla JavaScript) with no frameworks, bundlers, or external runtimes required.
- **Local-First Privacy:** All FIX messages, trade records, and capacity parameters stay on your workstation.
- **Editorial UI:** Warm, high-legibility interface pairing serif headings, clean sans-serif controls, and `tabular-nums` monospace telemetry for jitter-free live updates.

---

## Repository Structure

```text
fix-trade-recon-workbench/
├── index.html                  # Editorial landing page & suite hub
├── recon.html                  # FIX Trade Reconciliation Workbench
├── syscap_weakestlink.html     # System Capacity & Weakest Link Estimator
└── README.md                   # Project documentation
```
