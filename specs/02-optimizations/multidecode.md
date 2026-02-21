# MultiDecode Optimization Specification

## Overview
Generate tokens from multiple positions simultaneously using custom RoPE and attention masks for near-linear speedup.

## Core Concepts

### Graph-Based Token Generation
- **Linear Sequence**: Traditional autoregressive (one token at a time)
- **Tree Structure**: Multiple branches from common prefixes
- **Forest Structure**: Multiple independent trees processed together

### Implementation Requirements

#### 1. Position Manager
```python
class MultiPositionManager:
    def create_rope_positions(self, tree_structure: Dict) -> Tensor
    def create_attention_mask(self, tree_structure: Dict) -> Tensor
    def flatten_tree_to_sequence(self, tree: Dict) -> List[int]
```

#### 2. Parallel Decoder
```python
class ParallelDecoder:
    def decode_multiple_positions(self, input_ids: Tensor, position_ids: Tensor, 
                                  attention_mask: Tensor) -> Dict[int, Tensor]
    def extract_leaf_predictions(self, outputs: Tensor, leaf_positions: List[int]) -> List[Tensor]
```

#### 3. Branch Manager
```python
class BranchManager:
    def create_branches(self, prefix: List[int], num_branches: int) -> Dict
    def update_tree(self, tree: Dict, new_tokens: Dict[int, int]) -> Dict
    def prune_branches(self, tree: Dict, scores: Dict[int, float]) -> Dict
```

## Use Cases

### 1. Beam Search Acceleration
```python
# Traditional: Generate each beam sequentially
# MultiDecode: Generate all beams in single forward pass
beams = multidecode.parallel_beam_search(prompt, num_beams=8)
```

### 2. Multiple Questions
```python
# Answer multiple questions about same context simultaneously
questions = ["What?", "Why?", "How?", "When?"]
answers = multidecode.batch_decode(context, questions)
```

### 3. Parallel Reasoning Paths
```python
# Explore multiple reasoning strategies concurrently
strategies = ["step-by-step", "analogical", "causal", "counterfactual"]
results = multidecode.parallel_reasoning(problem, strategies)
```

## Configuration

```yaml
multidecode:
  max_branches: 16              # Maximum parallel branches
  position_encoding: "rope"     # Position encoding type
  mask_type: "causal_tree"      # Attention mask pattern
  batch_strategy: "dynamic"     # How to batch branches
  pruning:
    enabled: true
    strategy: "score_based"
    keep_top_k: 8
  memory_optimization:
    share_kv_cache: true       # Share KV cache across branches
    incremental_decode: true   # Only compute new tokens
```

## Integration with Other Optimizations

### With Entropix
- Use entropy to decide when to branch
- High entropy → more branches
- Merge branches based on quality

### With OmniKV
- Share context selection across branches
- Coordinate important token identification

## Test Scenarios

1. **Correctness**: Verify outputs match sequential generation
2. **Speedup**: Measure parallelization efficiency
3. **Memory Usage**: Track shared vs duplicated memory
4. **Branch Management**: Test creation, update, pruning
5. **Position Encoding**: Validate custom RoPE values

## Expected Outcomes
- 8x speedup for 8-branch scenarios
- Exact output matching (no approximations)
- Efficient memory sharing across branches
- Seamless integration with existing models