# OmniKV Optimization Specification

## Overview
Dynamic context selection leveraging inter-layer token importance similarity for efficient long-context inference.

## Core Concepts

### Key Insight
Within a single decode step, important tokens identified across successive layers exhibit high similarity.

### Strategy
1. Use "filter layers" to identify important tokens
2. Other layers reuse this selection
3. Retain full KV cache (no dropping)
4. Achieve 3.5x context extension

## Implementation Requirements

#### 1. Token Importance Analyzer
```python
class TokenImportanceAnalyzer:
    def compute_attention_sparsity(self, attention_weights: Tensor) -> Tensor
    def identify_important_tokens(self, layer_idx: int, attention: Tensor, 
                                  num_tokens: Union[int, float]) -> List[int]
    def measure_inter_layer_similarity(self, layer1_tokens: List[int], 
                                       layer2_tokens: List[int]) -> float
```

#### 2. Dynamic Context Selector
```python
class DynamicContextSelector:
    def __init__(self, filter_layers: List[int], selection_ratio: float)
    def select_context(self, layer_idx: int, full_kv_cache: Tensor) -> Tensor
    def update_selection_cache(self, layer_idx: int, selected_indices: List[int])
    def get_wait_layers(self, filter_layer: int) -> List[int]
```

#### 3. Cache Manager
```python
class OmniKVCacheManager:
    def store_full_cache(self, layer_idx: int, k: Tensor, v: Tensor)
    def retrieve_selected_cache(self, layer_idx: int, indices: List[int]) -> Tuple[Tensor, Tensor]
    def prefetch_for_layer(self, layer_idx: int)
```

## Configuration

```yaml
omnikv:
  filter_layers: [2, 8, 18]      # Layers for token selection
  selection_ratio: 0.067         # 6.7% of tokens selected
  wait_layers: 1                 # Full-cache layers after filter
  selector_type: "last"          # Selection strategy
  window_size: 16                # For windowed selectors
  cpu_offload:
    enabled: true                # Offload non-selected tokens
    num_threads: 8               # CPU threads for transfers
  dense_layers: true             # Full attention in wait layers
```

## Selection Strategies

### 1. Last Token (`selector_cls: "last"`)
- Select based on last token's attention
- Lowest latency, good for chat

### 2. Uniform Window (`selector_cls: "uniform"`)
- Average attention over window
- Balanced importance assessment

### 3. Exponential (`selector_cls: "exp"`)
- Exponentially weighted by recency
- Good for long documents

## Integration Requirements

### Model Patching
```python
# Replace cache class
model.kv_cache_class = OmniKVCache
# Patch transformer layers
for idx, layer in enumerate(model.layers):
    if idx in filter_layers:
        layer.is_filter_layer = True
```

### Memory Optimization
- CPU offloading for non-selected tokens
- Prefetching for selected tokens
- Coordinate with HeadInfer if both enabled

## Test Scenarios

1. **Context Extension**: Verify 450K tokens on single GPU
2. **Selection Quality**: Measure perplexity vs full attention
3. **Inter-layer Similarity**: Validate >90% overlap
4. **Performance**: 1.7x speedup verification
5. **Memory Usage**: Track GPU memory with long contexts

## Performance Tuning

### Finding Optimal Filter Layers
```python
# Set SAVE_SELECTED_IDX=layer_analysis.pkl
# Run inference and analyze inter-layer similarity
best_layers = analyze_layer_similarity("layer_analysis.pkl")
```

### LightLLM Integration
- Tensor parallelism support
- Multi-GPU token selection coordination
- Optimized triton kernels

## Expected Outcomes
- 128K → 450K context on single A100
- Near-original model performance
- 1.7x inference speedup
- Production-ready for deployment