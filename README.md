### Systems Engineer — LLM Inference, Distributed Training & Storage

Working on C++, Rust, and Python infrastructure across LLM serving runtimes, distributed training, tiered KV/NVMe storage, and streaming protocol diagnostics.

- **Current project**: [ApacheWang/inferdiff](https://github.com/ApacheWang/inferdiff) ([PyPI](https://pypi.org/project/inferdiff/) · [Live Demo](https://apachewang.github.io/inferdiff/)) — zero-dependency Python 3.10+ CLI & proxy for streaming LLM wire checks (`uvx inferdiff doctor`), chunk-jitter-tolerant frame diffs (`inferdiff diff`), live failover auditing (`inferdiff proxy`), and `<80 KiB` offline HTML frame waterfalls.
- **Inference, quantization & KV storage**: upstream fixes merged in `ggml-org/llama.cpp`, `deepseek-ai/3FS`, `kvcache-ai/Mooncake`, `LMCache/LMCache`, `sgl-project/SpecForge`, `vllm-project/compressed-tensors`, `mlc-ai/xgrammar`, `lancedb/lancedb`, and `qdrant/qdrant`.
- **Distributed training, post-training & agents**: upstream fixes merged in `deepspeedai/DeepSpeed`, `unslothai/unsloth`, `NVIDIA-NeMo/Automodel`, `ByteDance-Seed/VeOmni`, `mlfoundations/open_clip`, `huggingface/sentence-transformers`, `agentscope-ai/agentscope`, `decoderesearch/SAELens`, and `TransformerLensOrg/TransformerLens`.
- **Systems, data & scientific computing**: upstream fixes merged in `nushell/nushell`, `redis/redis-py`, `kornia/kornia`, `feast-dev/feast`, `cvxpy/cvxpy`, and `pydata/xarray`.
