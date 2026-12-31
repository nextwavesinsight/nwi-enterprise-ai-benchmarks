# NextWaves Insight: Enterprise AI Infrastructure Benchmarks (Q1 2027)

Open, machine-readable cloud GPU hourly rate cards and LLM token API pricing snapshots used by the zero-signup [Cloud GPU Inference TCO Calculator (v2.3)](https://nextwavesinsight.com/tools/gpu-inference-tco-calculator/) and our companion [Best Cloud GPU Providers for Enterprise AI Inference guide](https://nextwavesinsight.com/best-cloud-gpu-providers-enterprise-ai-inference-2026/).

Licensed under **CC-BY-4.0**. Vendor developer relations and platform engineering teams are welcome to open a Pull Request or Issue with updated public rate-card URLs to keep Q1 2027 figures current.

## Cloud GPU Hourly Rate Cards (`data/cloud_gpu_hourly_rates_q1_2027.*`)

| GPU | VRAM (GB) | RunPod Pod ($/hr) | RunPod Serverless ($/sec) | Vast.ai Median ($/hr) | AWS Single ($/hr) | AWS 8-GPU Node ($/hr) | Notes |
|---|---:|---:|---:|---:|---:|---:|---|
| L4 | 24 | $0.69 | $0.00031 | $0.44 | $0.81 | $6.48 | Small 8B FP16/FP8 workloads |
| L40S | 48 | $0.86 | $0.00048 | $0.78 | $1.86 | $14.88 | Mid 32B FP8 workloads |
| A100 | 80 | $1.64 | $0.00076 | $1.18 | $4.10 | $32.77 | General enterprise inference |
| RTX Pro 6000 | 96 | $1.89 | $0.00084 | $1.55 | $4.95 | $39.60 | Extra KV-cache headroom vs 80 GB |
| H100 PCIe | 80 | $2.39 | $0.00116 | $2.53 | $6.88 | $55.04 | AWS single-GPU p5.4xlarge tier |
| H100 SXM | 80 | $2.69 | $0.00129 | $2.75 | $6.88 | $55.04 | Higher memory bandwidth SXM tier |
| H200 | 141 | $3.59 | $0.00162 | $3.45 | $7.90 | $63.20 | 8-GPU minimum node on hyperscalers |
| B200 | 180 | $8.99 | $0.00295 | $5.90 | $11.20 | $89.60 | Frontier MoE and 70B+ FP16 |

## LLM Token API Rate Cards (`data/llm_token_api_rates_q1_2027.*`)

| Model | Input ($/1M) | Output ($/1M) | Cache Hit ($/1M) | Snapshot |
|---|---:|---:|---:|---|
| DeepSeek-V4.1-Flash-1017 (Off-Peak) | $0.15 | $0.60 | $0.003 | 2026-12 |
| DeepSeek-V4.1-Flash-1017 (Peak) | $0.30 | $1.20 | $0.006 | 2026-12 |
| Claude Sonnet 5.5 | $2.00 | $10.00 | $0.200 | 2026-12 |
| Claude Opus 5.5 | $4.00 | $20.00 | $0.400 | 2026-12 |
| Claude Fable 5.2 | $8.00 | $40.00 | $0.800 | 2026-12 |

## Methodology Notes

- Always-on production cluster math uses 730 hours/month (365 x 24 / 12); business hours uses 220 hours/month.
- Storage and egress add-ons modeled in the calculator: RunPod $0.07/GB-mo NVMe ($0 egress), Vast.ai $0.05/GB-mo NVMe ($16/TB egress), AWS $0.08/GB-mo EBS ($0.09/GB egress).
- Full interactive model (URL-shareable scenarios, CSV/JSON export): https://nextwavesinsight.com/tools/gpu-inference-tco-calculator/
- Editorial & research methodology: https://nextwavesinsight.com/methodology/
