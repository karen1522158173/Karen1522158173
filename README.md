# Hi, I'm Kailun Liu

I'm a master's student in **Information and Communication Engineering** at **Beijing University of Chemical Technology**. I build **AI agents** and **LLM inference infrastructure**, and develop algorithms for **computer vision and remote sensing**.

## Featured Projects

### Qwen2.5 W4A16 Decode Optimization

I optimized single-token decoding for Qwen2.5-0.5B on an RTX 4090. The project combines activation-calibrated 4-bit weight quantization with a Triton kernel that fuses weight unpacking, dequantization, gate/up projection, and SwiGLU. I integrated the kernel into vLLM and validated the single-token path with CUDA Graph capture. [Source code](https://github.com/karen1522158173/qwen25-4090-w4-decode)

- Across an 18-layer weight rotation, W3 reduced P50 latency by **16.8%** compared with W2 plus a separate activation kernel. [Kernel benchmark](https://github.com/karen1522158173/qwen25-4090-w4-decode/blob/main/results/microbench/gate_up_rotate18_w2_w3.json)
- At concurrency 1 with 128 input and 128 output tokens per request, median vLLM output throughput across three runs increased from **653.94 to 663.63 tokens/s (+1.48%)**. [Serving benchmark](https://github.com/karen1522158173/qwen25-4090-w4-decode/blob/main/results/summary.json)

### Salty-LLM-Platform

I built a training and deployment platform for a Chinese LLM, starting with a **21M-parameter TinyLM**. It includes a unified entry point for pretraining, SFT, DPO, and GRPO, along with an OpenAI-compatible inference API, streaming responses, and a React console for managing checkpoints and training runs. [Source code](https://github.com/karen1522158173/Salty-LLM-Platform)

### LiquiScope-A

An AI agent prototype for research on liquidity in China's A-share market. It connects market data tools with liquidity analysis, analyst workflows, risk review, human approval, and structured report generation.

### Hello Agent

A collection of hands-on experiments with LLM tool calling, ReAct, Plan-and-Solve, and multi-agent workflows built with LangGraph, AutoGen, and AgentScope. [Source code](https://github.com/karen1522158173/agent)

## Experience

### Calculet Semiconductor Technologies · LLM Algorithm Intern
**August 2026 – Present**

- Contributed to an on-device model deployment and evaluation toolchain covering dataset evaluation, performance, perplexity, and stability. Implemented backend routing, model compatibility checks, and Pydantic validation for evaluation inputs and outputs.
- Validated compiled, quantized models on in-house AI accelerators. Built fixed-window perplexity regression tests, measured time to first token and time per output token across prefill and decode workloads, and used runtime tensor dumps to verify bit-exact agreement.
- Built an MCP tool for reusing engineering workflows across agent sessions. It extracts procedures and troubleshooting steps from Codex and Pi sessions, indexes them with SQLite FTS5, and retrieves relevant examples for future tasks.

### Whaty · AI Application R&D Intern
**April 2026 – July 2026**

- Built literature retrieval and full-text analysis workflows for **TumorChat**, a medical research assistant. Used PubMed, Europe PMC, and open-access PMC articles to generate evidence cards and cross-paper comparison tables.
- Developed citation verification that resolves PMIDs and DOIs through PubMed and Crossref, checks title matches, and compares attributed claims with the source text. Implemented outline-driven, section-by-section generation with SSE streaming for long-form literature reviews.
- Reworked the presentation generation pipeline to support configurable slide counts, background generation, and editable PowerPoint export.

### Aerospace Information Research Institute, Chinese Academy of Sciences · Algorithm Engineering Intern
**October 2025 – January 2026**

- Developed a parameterized **SAR echo simulator** that generates complex echoes from platform motion, target range, chirp signals, and a point-scatterer model. The simulator provided controlled inputs for debugging SAR imaging algorithms.
- Built a **YOLOv5s → ONNX → TensorRT FP16** deployment pipeline for SAR and optical imagery. The detector achieved **98% precision** on a 1,000-image test set. Inference throughput reached **50 FPS** on Jetson AGX Orin.
- Integrated simulation, imaging, detection, and tracking on Jetson AGX Orin. Built a PyQt5 desktop interface and connected it to the device through FastAPI and SFTP for task submission, status updates, and result retrieval.

## Research

- **MCDCA-Net** combines hybrid convolution and dynamic channel attention for SAR image registration.
- **SAMR-Net** uses semantic guidance and adaptive multiscale processing for optical–SAR image registration.
- **BACF-UNet** adapts U-Net for vehicle detection in SAR imagery.
- My research also includes change-guided attention for remote sensing change detection.

## Technical Skills

- **LLM infrastructure** · PyTorch, Triton, CUDA Graphs, Nsight Systems, vLLM, ONNX, TensorRT, Linux
- **AI agents and applications** · Python, LangGraph, MCP, RAG, tool calling, FastAPI, Django, SQLite
- **Computer vision and algorithms** · Python, C++, OpenCV, YOLOv5, NumPy, SciPy, SAR imaging and registration

## Education

- **Beijing University of Chemical Technology** · M.S. in Information and Communication Engineering, expected June 2027
- **Southwest University of Science and Technology** · B.Eng. in Information Countermeasure Technology, June 2023

## Contact

[16699178595@163.com](mailto:16699178595@163.com)
