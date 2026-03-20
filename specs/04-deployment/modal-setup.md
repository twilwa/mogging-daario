# Modal Deployment Specification

## Overview
Production deployment of optimized inference system on Modal infrastructure.

## Container Setup

### Base Image
```python
optimized_image = (
    modal.Image.debian_slim(python_version="3.12")
    .pip_install(
        "torch==2.5.0",
        "transformers==4.51.0",
        "vllm==0.9.1",
        "flash-attn==2.6.3",
        extra_index_url="https://download.pytorch.org/whl/cu128"
    )
    .pip_install(
        # Our optimizations
        "./entropix",
        "./headinfer", 
        "./multidecode",
        "./omnikv"
    )
    .env({
        "HF_HUB_ENABLE_HF_TRANSFER": "1",
        "VLLM_USE_V1": "1",
        "TORCH_CUDA_ARCH_LIST": "8.0;8.6;9.0"  # A100, A6000, H100
    })
)
```

### Volume Management
```python
# Model weights
model_vol = modal.Volume.from_name("model-weights", create_if_missing=True)

# KV cache for offloading
kv_cache_vol = modal.Volume.from_name("kv-cache-offload", create_if_missing=True)

# Persistent state
state_vol = modal.Volume.from_name("optimization-state", create_if_missing=True)
```

## Deployment Configurations

### Development (Cost-Optimized)
```python
@app.function(
    image=optimized_image,
    gpu=modal.gpu.A10G(count=1),
    memory=32768,  # 32GB RAM
    timeout=600,
    volumes={
        "/models": model_vol,
        "/cache": kv_cache_vol
    }
)
def serve_dev():
    # 4-bit quantized, reduced context
    config = {
        "model": "Qwen3-Coder-480B-4bit",
        "max_context": 32768,
        "optimizations": {
            "omnikv": {"selection_ratio": 0.1},
            "entropix": {"enabled": True}
        }
    }
```

### Production (Performance-Optimized)
```python
@app.function(
    image=optimized_image,
    gpu=modal.gpu.A100(count=8, size="80GB"),
    memory=512000,  # 512GB RAM
    cpu=32,
    timeout=3600,
    volumes={
        "/models": model_vol,
        "/cache": kv_cache_vol,
        "/state": state_vol
    },
    secrets=[modal.Secret.from_name("api-keys")]
)
def serve_prod():
    config = {
        "model": "Qwen3-Coder-480B-A35B-Instruct",
        "dtype": "bf16",
        "max_context": 262144,
        "tensor_parallel": 8,
        "optimizations": {
            "omnikv": {"enabled": True, "filter_layers": [2, 8, 18]},
            "headinfer": {"enabled": True, "gpu_memory_limit": "70GB"},
            "multidecode": {"enabled": True, "max_branches": 16},
            "entropix": {"enabled": True, "cot_parallel": True}
        }
    }
```

### Scaling Configuration
```python
@app.function(
    # ... hardware config ...
    scaledown_window=900,  # 15 minutes
    max_inputs=32,         # Concurrent requests
    container_idle_timeout=300
)
@modal.web_server(port=8000, startup_timeout=600)
def serve_autoscale():
    # Autoscaling endpoint
    pass
```

## Monitoring & Observability

### Metrics Collection
```python
class ModalMetrics:
    def __init__(self):
        self.stats = {
            "tokens_per_second": [],
            "memory_usage": [],
            "cache_hit_rate": [],
            "optimization_overhead": []
        }
    
    @modal.method()
    def log_metrics(self, metrics: Dict):
        # Log to Modal's monitoring
        pass
```

### Health Checks
```python
@app.function()
def health_check():
    checks = {
        "model_loaded": check_model_loaded(),
        "optimizations_active": check_optimizations(),
        "memory_available": check_memory(),
        "gpu_utilization": check_gpu()
    }
    return {"status": "healthy" if all(checks.values()) else "degraded", 
            "checks": checks}
```

## Deployment Patterns

### Blue-Green Deployment
```python
# Deploy new version
modal deploy inference_v2.py --name inference-green

# Test green deployment
curl https://workspace--inference-green-serve.modal.run/health

# Switch traffic
modal app update inference --env GREEN_ACTIVE=true
```

### Canary Deployment
```python
@app.function()
def route_request(request):
    if random.random() < 0.1:  # 10% to canary
        return canary_inference(request)
    return stable_inference(request)
```

## Cost Optimization

### Spot Instance Usage
```python
@app.function(
    gpu=modal.gpu.A100(count=4, size="40GB", spot=True),
    retries=2
)
```

### Dynamic GPU Selection
```python
def select_gpu(context_length: int, model_size: str):
    if context_length < 32768 and model_size == "small":
        return modal.gpu.T4()
    elif context_length < 131072:
        return modal.gpu.A10G()
    else:
        return modal.gpu.A100(size="80GB")
```

## Expected Outcomes
- Sub-second cold starts with optimization caching
- Linear scaling with GPU count
- Cost-effective development environment
- Production-ready reliability