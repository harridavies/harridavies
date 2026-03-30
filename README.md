# Harri Davies | AI Systems Engineer 🏎️🤖

I build high-performance infrastructure to bridge the gap between low-level hardware constraints and high-level agentic intelligence.

---

## 🛠️ The Technical Core
> *"Controlling complexity is the essence of computer programming."* — Brian Kernighan

I specialise in the intersection of **low-latency systems** and **AI orchestration**.

- **Systems Programming:** C++23 and Python with a focus on kernel-bypass (AF_XDP), zero-copy data planes, and NUMA-aware memory management.  
- **AI Orchestration:** LangGraph and `asyncio` for building agentic RAG pipelines and deterministic validation engines.  
- **Performance Engineering:** Focused on tail latency (P99.99) and maximising throughput in data-intensive environments.  

---

## 🚀 Featured Project: Porth-IO
> *"People who are really serious about software should make their own hardware."* — Alan Kay

A C++23 logic layer for compound semiconductor interconnects designed for sub-microsecond determinism.

- **The Problem:** Standard Linux networking stacks and kernel overhead introduce millisecond-level jitter, making them unsuitable for real-time semiconductor control loops.  
- **The Solution:** Engineered a hardware-software co-design using AF_XDP for kernel bypass and lock-free SPSC ring buffers to eliminate context switching and cache contention.  
- **The Metric:** Achieved a verified P99.99 internal logic latency of < 800ns on bare-metal simulations.  

🔗 [Link to Repository](https://github.com/Porth-IO/porth-low-latency-showcase) 

---

## 🧰 The Toolkit

| Category                  | Technologies                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **High-Performance**     | C++23, AF_XDP, PCIe Gen 5/6, SIMD, Lock-free Concurrency                    |
| **AI/ML Logic**          | Python, LangGraph, Agentic RAG, spaCy, Databricks, Azure                    |
| **Infrastructure/DevOps**| Docker, eBPF Observability, Linux Kernel Tuning, Google Benchmark           |

---

## 📈 Proof of Work
> *"Quality is not an act, it is a habit."* — Aristotle

- **Throughput Optimization:** Delivered 5× throughput gains in a production AI environment via custom asynchronous orchestration.  
- **Reliability Engineering:** Built a deterministic validation engine that reduced critical inference errors by 86%.  
- **Operational Impact:** Automated research workflows to save a technical team 12+ hours per person weekly.  

---

## 📫 Get In Touch

- **LinkedIn:** [linkedin.com/in/harri-davies/](https://linkedin.com/in/harri-davies/)
- **Portfolio:** [harridavies.com](https://harridavies.com)
- **Email:** [harridavies03@gmail.com](mailto:harridavies03@gmail.com)

---

> *"Simplicity is the ultimate sophistication."* — Leonardo da Vinci
