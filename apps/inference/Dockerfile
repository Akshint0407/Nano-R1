# syntax=docker/dockerfile:1

# ---------------------------------------------------------------------------
# Stage 1: download the fine-tuned Nano-R1 model from Hugging Face and convert
# it to a quantized GGUF file that llama.cpp can run on a CPU.
# The Hub repo only ships merged 16-bit safetensors (plus a LoRA adapter), so
# the conversion happens here, once, at build time.
# ---------------------------------------------------------------------------
FROM python:3.11-slim AS gguf

ARG HF_MODEL_REPO=Akshint47/Nano_R1_Model
ARG GGUF_QUANT=Q4_K_M
ARG LLAMA_CPP_REF=master

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential cmake git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build

RUN git clone --depth 1 --branch ${LLAMA_CPP_REF} https://github.com/ggml-org/llama.cpp.git

# CPU-only torch keeps this stage small; the converter only needs it to read tensors.
RUN pip install --no-cache-dir --index-url https://download.pytorch.org/whl/cpu torch \
    && pip install --no-cache-dir "transformers>=4.45" sentencepiece protobuf numpy \
        huggingface_hub ./llama.cpp/gguf-py

# Build only the quantize tool.
RUN cmake -S llama.cpp -B llama.cpp/build -DGGML_NATIVE=OFF -DLLAMA_CURL=OFF -DLLAMA_BUILD_TESTS=OFF \
    && cmake --build llama.cpp/build --target llama-quantize -j"$(nproc)"

# Download the merged weights + tokenizer (the LoRA adapter files are skipped).
RUN python -c "from huggingface_hub import snapshot_download; \
snapshot_download('${HF_MODEL_REPO}', local_dir='/build/hf_model', \
ignore_patterns=['adapter_*', '*.md', '.gitattributes'])"

RUN python llama.cpp/convert_hf_to_gguf.py /build/hf_model --outtype f16 --outfile /build/model-f16.gguf \
    && rm -rf /build/hf_model \
    && ./llama.cpp/build/bin/llama-quantize /build/model-f16.gguf /build/nano-r1.gguf ${GGUF_QUANT} \
    && rm /build/model-f16.gguf

# ---------------------------------------------------------------------------
# Stage 2: the serving image (FastAPI + llama-cpp-python) with the model baked in.
# ---------------------------------------------------------------------------
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential cmake git \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

ARG INSTALL_GPU_DEPS=false

RUN pip install --no-cache-dir fastapi "uvicorn[standard]" pydantic llama-cpp-python==0.3.4 huggingface_hub && \
    if [ "$INSTALL_GPU_DEPS" = "true" ]; then pip install --no-cache-dir -r requirements.txt; fi

COPY --from=gguf /build/nano-r1.gguf /models/nano-r1.gguf

ARG HF_MODEL_REPO=Akshint47/Nano_R1_Model
ENV USE_LLAMA_CPP=true \
    LLAMA_CPP_MODEL_PATH=/models/nano-r1.gguf \
    BASE_MODEL_NAME=${HF_MODEL_REPO} \
    PYTHONUNBUFFERED=1

COPY app/ ./app/

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
