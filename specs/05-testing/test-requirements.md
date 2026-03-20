# Testing Requirements Specification

## Overview
Comprehensive testing strategy for optimization implementations and integrated system.

## Test Categories

### 1. Unit Tests
Test individual components in isolation.

#### Entropix Tests
```python
def test_entropy_calculation():
    # Known distributions with expected entropy
    uniform_logits = torch.ones(32000) / 32000
    assert abs(calculate_entropy(uniform_logits) - 10.45) < 0.01
    
def test_quadrant_detection():
    # Test boundary conditions
    assert get_quadrant(0.3, 0.2) == "low_low"
    assert get_quadrant(0.8, 0.6) == "high_high"
```

#### HeadInfer Tests  
```python
def test_head_importance_scoring():
    # Mock attention weights
    attention = torch.randn(32, 16, 1024, 1024)
    scores = score_heads(attention)
    assert scores.shape == (32, 16)
    assert (scores >= 0).all() and (scores <= 1).all()

def test_offload_manager():
    # Test CPU-GPU transfers
    manager = OffloadManager(gpu_limit=1024**3, cpu_limit=128*1024**3)
    data = torch.randn(32, 16, 1024, 128)
    manager.offload_heads(layer=0, heads=[0,1,2], data=data)
    loaded = manager.load_heads(layer=0, heads=[0,1,2])
    assert torch.allclose(data[:, [0,1,2]], loaded, atol=1e-5)
```

### 2. Integration Tests
Test optimization combinations and interactions.

```python
def test_omnikv_headinfer_integration():
    # Both optimizations together
    model = load_model("test-model")
    model = patch_for_omnikv(model)
    model = patch_for_headinfer(model)
    
    output = model.generate("Test prompt", max_length=100)
    assert len(output) > 0
    assert measure_memory_usage() < baseline * 0.5
```

### 3. Performance Tests

#### Benchmarks
```python
@pytest.mark.benchmark
def test_generation_throughput():
    speeds = []
    for optimization in ["none", "omnikv", "headinfer", "multidecode", "all"]:
        model = load_optimized_model(optimization)
        start = time.time()
        tokens = model.generate(LONG_PROMPT, max_length=1000)
        speed = len(tokens) / (time.time() - start)
        speeds.append(speed)
    
    # Verify improvements
    assert speeds[1] > speeds[0] * 1.5  # OmniKV 1.5x
    assert speeds[2] > speeds[0] * 1.3  # HeadInfer 1.3x
    assert speeds[3] > speeds[0] * 2.0  # MultiDecode 2x
    assert speeds[4] > speeds[0] * 3.0  # Combined 3x
```

#### Memory Tests
```python
def test_memory_efficiency():
    # Test context extension
    model = load_optimized_model("all")
    
    # Should handle 4M tokens on 24GB GPU
    long_context = "token " * 4_000_000
    output = model.generate(long_context, max_length=100)
    
    assert get_gpu_memory_usage() < 24 * 1024**3
```

### 4. Correctness Tests

#### Output Validation
```python
def test_output_consistency():
    # Ensure optimizations don't change outputs
    baseline = load_model("base")
    optimized = load_optimized_model("all")
    
    for prompt in TEST_PROMPTS:
        base_out = baseline.generate(prompt, seed=42)
        opt_out = optimized.generate(prompt, seed=42)
        
        # Allow minor variations but ensure semantic equivalence
        assert compute_similarity(base_out, opt_out) > 0.95
```

### 5. Stress Tests

```python
def test_extreme_context():
    model = load_optimized_model("all")
    
    # Maximum supported context
    context = generate_context(tokens=262144)
    output = model.generate(context, max_length=1000)
    assert len(output) > 0

def test_concurrent_requests():
    # Simulate production load
    app = create_modal_app()
    
    async def make_request():
        return await app.generate.remote("Test prompt")
    
    # 100 concurrent requests
    results = await asyncio.gather(*[make_request() for _ in range(100)])
    assert all(len(r) > 0 for r in results)
```

## Test Data

### Datasets
1. **Short prompts**: Common queries (< 1K tokens)
2. **Long contexts**: Documents, code (10K - 100K tokens)  
3. **Extreme contexts**: Stress testing (> 100K tokens)
4. **Edge cases**: Empty, repetitive, adversarial

### Expected Outputs
- Reference outputs from base model
- Performance baselines
- Memory usage targets

## CI/CD Integration

### Pre-commit Tests
```yaml
# .github/workflows/test.yml
- name: Unit Tests
  run: pytest tests/unit -v

- name: Integration Tests  
  run: pytest tests/integration -v

- name: Quick Performance Check
  run: pytest tests/performance -m "not slow"
```

### Nightly Tests
```yaml
- name: Full Test Suite
  run: pytest tests/ -v --runslow

- name: Memory Leak Detection
  run: pytest tests/memory --memray

- name: Production Simulation
  run: python tests/simulate_production.py
```

## Test Utilities

### Mock Models
```python
class MockModel:
    """Lightweight model for testing"""
    def __init__(self, size="small"):
        self.config = get_mock_config(size)
        self.layers = create_mock_layers(self.config)
```

### Metric Collection
```python
class TestMetrics:
    def measure_throughput(self, model, prompts):
        # Tokens per second
        
    def measure_memory(self, model, context_lengths):
        # Peak memory usage
        
    def measure_quality(self, model, test_set):
        # Perplexity, BLEU, etc.
```

## Success Criteria
1. All unit tests pass
2. Integration tests show expected speedups
3. Memory usage within targets
4. Output quality maintained
5. Stress tests complete without crashes