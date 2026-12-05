# Hi, I'm Kailun Liu

I'm a master's student in **Information and Communication Engineering** at **Beijing University of Chemical Technology**. I build **AI agents**, develop **LLM inference infrastructure**, and work on **computer vision and remote sensing algorithms**.

## Featured Work

### LLM Inference Infrastructure

**[Qwen2.5 W4A16 Decode Optimization](https://github.com/karen1522158173/qwen25-4090-w4-decode)**

Optimized single-token decoding for Qwen2.5-0.5B on an RTX 4090. I implemented activation-calibrated 4-bit weight quantization and wrote Triton kernels that fuse weight unpacking, dequantization, matrix–vector multiplication, and SwiGLU. I integrated the kernels into vLLM and benchmarked them with CUDA Graphs.

- Across an 18-layer weight rotation, the fused W3 kernel reduced P50 latency by **16.8%** compared with W2 plus a separate activation kernel.
- In a vLLM benchmark at concurrency 1 with 128 input and 128 output tokens per request, median output throughput across three runs increased from **653.94 to 663.63 tokens/s**.

See the [18-layer benchmark](https://github.com/karen1522158173/qwen25-4090-w4-decode/blob/main/results/microbench/gate_up_rotate18_w2_w3.json) and [serving results](https://github.com/karen1522158173/qwen25-4090-w4-decode/blob/main/results/summary.json).

**[Salty-LLM-Platform](https://github.com/karen1522158173/Salty-LLM-Platform)**  
A Chinese LLM training and deployment project covering TinyLM, pretraining, SFT, DPO, and GRPO, with FastAPI inference and a React web console.

### AI Agent Development

**LiquiScope-A**  
A research agent prototype for A-share market liquidity. It connects market-data tools with liquidity analysis, role-based analyst workflows, risk review, human approval, and structured report generation.

**[Hello Agent](https://github.com/karen1522158173/agent)**  
A collection of agent experiments covering LLM tool calling, ReAct, Plan-and-Solve, and multi-agent workflows with LangGraph, AutoGen, and AgentScope.

### Algorithm Development

My research covers SAR image registration, object detection, and remote sensing change detection.

- **MCDCA-Net** combines hybrid convolutions and dynamic channel attention for SAR image registration.
- **SAMR-Net** uses semantic guidance and adaptive multiscale registration for optical–SAR imagery.
- **BACF-UNet** adapts U-Net for vehicle detection in SAR images.
- I have also worked on change-guided attention for remote sensing change detection.

## Experience

**Aerospace Information Research Institute, Chinese Academy of Sciences**  
AI Application R&D Intern · October 2025 – January 2026

Built and integrated an aerospace target imaging and recognition system on NVIDIA Jetson AGX Orin. The pipeline connected SAR echo simulation, SAR imaging, YOLOv5 object detection, result export, and communication between the host PC and the edge device.

## Tools I Work With

- **Inference infrastructure** — PyTorch, Triton, CUDA Graphs, Nsight Systems, vLLM, TensorRT, Linux
- **Agent development** — Python, LangGraph, RAG, tool calling, FastAPI, DuckDB
- **Algorithm development** — Python, C++, OpenCV, YOLOv5, NumPy, SciPy

## Education

- **Beijing University of Chemical Technology** — M.S. candidate in Information and Communication Engineering, 2024–2027 (expected)
- **Southwest University of Science and Technology** — B.Eng. in Information Countermeasure Technology, 2019–2023

## Contact

[16699178595@163.com](mailto:16699178595@163.com)
