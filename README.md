# Local LLM GPU Server Calculator (2026)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

Zero-dependency browser calculator for local LLM hardware sizing:
- **VRAM Ceiling & OOM Check**: Weights + KV cache (FP16 / INT8 / INT4) + OS overhead + concurrency across 12 GPUs / Apple Silicon systems.
- **Bandwidth Roofline Speed (	ok/s)**: Single-user decode speed upper bound & estimated real-world throughput.
- **2026 KEPCO Progressive Electricity & WOL Savings**: Residential progressive tiers (including 1,000 kWh superuser tier) vs Wake-on-LAN & commercial office tariffs.
- **3-Year TCO & Cloud Break-Even**: Interactive 36-month SVG chart with one-click Tab 2 electricity cost sync.
- **5-Second Hardware Audit One-Liners**: Copy-ready Windows PowerShell and Linux cgroup/GPU gate commands.

Live demo: https://wjsghk7664.github.io/gpu-roofline-calc/