### Systems Engineer — LLM Inference, Storage & Wire Diagnostics

Working on C++, Rust, and Python infrastructure across LLM serving runtimes, tiered KV/NVMe storage, and streaming protocol diagnostics.

- **Current project**: [ApacheWang/inferdiff](https://github.com/ApacheWang/inferdiff) ([PyPI](https://pypi.org/project/inferdiff/) · [Live Demo](https://apachewang.github.io/inferdiff/)) — zero-dependency Python 3.10+ CLI & proxy for streaming LLM wire checks (`uvx inferdiff doctor`), chunk-jitter-tolerant frame diffs (`inferdiff diff`), live failover auditing (`inferdiff proxy`), and `<80 KiB` offline HTML frame waterfalls.
- **Inference & KV storage**: upstream fixes merged in `ggml-org/llama.cpp`, `deepseek-ai/3FS`, `kvcache-ai/Mooncake`, `LMCache/LMCache`, and `mlc-ai/xgrammar`.
- **Training, agents & tooling**: upstream fixes merged in `NVIDIA-NeMo/Automodel`, `agentscope-ai/agentscope`, `decoderesearch/SAELens`, and `nushell/nushell`.
