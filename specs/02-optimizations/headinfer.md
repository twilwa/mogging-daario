# HeadInfer Optimization Specification

## Overview
Memory-efficient inference through head-wise KV cache offloading, enabling massive context lengths on consumer GPUs.

## Core Concepts

### Head-wise Management
- **Principle**: Not all attention heads are equally important at each step
- **Strategy**: Keep important heads on GPU, offload others to CPU
- **Benefit**: 128GB → 1GB GPU memory for KV cache

### Implementation Requirements

#### 1. Head Importance Scorer
```python
class HeadImportanceScorer:
    def score_heads(self, attention_weights: Tensor) -> Tensor
    def select_active_heads(self, scores: Tensor, keep_ratio: float) -> List[int]
    def update_importance_history(self, layer: int, head_scores: Tensor)
```

#### 2. Offload Manager
```python
class OffloadManager:
    def __init__(self, gpu_memory_limit: int, cpu_memory_limit: int)
    def offload_heads(self, layer: int, head_indices: List[int], kv_cache: Tensor)
    def load_heads(self, layer: int, head_indices: List[int]) -> Tensor
    def async_transfer(self, direction: str, data: Tensor) -> Future
```

#### 3. Cache Coordinator
```python
class HeadwiseCacheCoordinator:
    def forward_with_offloading(self, hidden_states: Tensor, layer_idx: int) -> Tensor
    def prefetch_next_layer(self, layer_idx: int)
    def synchronize_transfers(self)
```

## Integration Requirements

### Model Patching
```python
# Patch attention layers
def patch_model_for_headinfer(model):
    for layer in model.layers:
        layer.attention = HeadwiseAttention(layer.attention)
```

### Memory Management
- Track GPU/CPU memory usage
- Implement memory pressure responses
- Handle OOM gracefully

## Configuration

```yaml
headinfer:
  filter_layers: [2, 8, 18]  # Layers to use for head selection
  num_wait_layers: 1         # Layers to keep fully on GPU
  selection_ratio: 0.1       # Fraction of heads to keep active
  async_transfer: true       # Enable async CPU-GPU transfers
  prefetch_depth: 2          # Layers to prefetch ahead
  memory_limits:
    gpu_kv_cache: 1GB
    cpu_kv_cache: 128GB
```

## Performance Optimizations

### Asynchronous Transfers
- Overlap computation with data movement
- Use CUDA streams for parallelism
- Implement double buffering

### Head Selection Strategies
- **Last-token**: Based on last token's attention
- **Window**: Recent N tokens' attention patterns  
- **Exponential**: Weighted by recency

## Test Scenarios

1. **Memory Efficiency**: Verify 128GB → 1GB reduction
2. **Context Length**: Test 4M token sequences
3. **Transfer Overhead**: Measure async transfer impact
4. **Accuracy**: Compare with full KV cache baseline
5. **Head Selection**: Validate importance scoring

## Expected Outcomes
- 4M token context on 24GB GPUs
- <5% performance degradation
- Seamless integration with existing models
- Production-ready stability