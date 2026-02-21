# Entropix Optimization Specification

## Overview
Entropy-based sampling and parallel CoT decoding for improved generation quality.

## Core Concepts

### Entropy Metrics
- **Entropy**: Uncertainty in next token prediction
- **Varentropy**: Variance in uncertainty across possible tokens
- **Quadrants**: Low/High entropy × Low/High varentropy

### Implementation Requirements

#### 1. Entropy Calculator
```python
class EntropyCalculator:
    def calculate_entropy(self, logits: Tensor) -> float
    def calculate_varentropy(self, logits: Tensor) -> float
    def get_quadrant(self, entropy: float, varentropy: float) -> str
```

#### 2. Adaptive Sampler
```python
class AdaptiveSampler:
    def sample(self, logits: Tensor, entropy: float, varentropy: float) -> int
    # Adjusts temperature, top_p, top_k based on entropy quadrant
```

#### 3. Parallel CoT Handler
```python
class ParallelCoTHandler:
    def should_branch(self, entropy_state: dict) -> bool
    def manage_branches(self, active_branches: list) -> list
    def merge_branches(self, branch_outputs: list) -> str
```

## Integration Points

### With Base Model
- Hook into logits generation
- Modify sampling procedure
- Track token-level metrics

### With MultiDecode
- Coordinate branch creation
- Share entropy analysis
- Optimize parallel paths

## Configuration

```yaml
entropix:
  thresholds:
    high_entropy: 0.7
    high_varentropy: 0.5
  sampling_adjustments:
    low_low: {temperature: 0.3, top_p: 0.9}
    low_high: {temperature: 0.5, top_p: 0.95}
    high_low: {temperature: 0.7, top_p: 0.98}
    high_high: {temperature: 0.9, top_p: 1.0}
  cot:
    enable_parallel: true
    max_branches: 4
    merge_strategy: "weighted_vote"
```

## Test Scenarios

1. **Entropy Calculation**: Verify correct entropy/varentropy values
2. **Quadrant Detection**: Test boundary conditions
3. **Sampling Behavior**: Validate adaptive sampling
4. **CoT Branching**: Test parallel reasoning paths
5. **Performance**: Measure overhead vs quality improvement

## Expected Outcomes
- Improved reasoning on complex tasks
- Better handling of uncertain contexts
- Reduced hallucination in high-entropy states
- Maintained generation speed with quality gains