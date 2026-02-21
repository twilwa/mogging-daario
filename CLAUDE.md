# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Mogging Daario - LLM Inference Optimization Framework

## IMPORTANT

By default you're configured to use the most powerful model available, but the quota is very limited. As such, we want to minimize the filling of your context window with anything unnecessary, and delegate tasks to subagents whenever possible. Make liberal use of your RepoPrompt MCP tool to build context and research parts of the codebase as well as create sophisticated plans. Your gpt-5 agent is your 'workhorse' for implementations, less involved research, and execution, tokens are reasonably priced.

## Project Overview

This project implements cutting-edge LLM inference optimizations to achieve maximum performance on Modal deployment infrastructure. The focus is on optimizing large language models (particularly Qwen3-Coder-480B and DeepCogito Cogito-v2) for autonomous code generation agents and high-performance inference.

## Development Environment & Commands

### Environment Management (uv)

```bash
# Install/sync dependencies
uv sync

# Activate virtual environment
uv shell

# Add new dependency
uv add package-name

# Add dev dependency
uv add --dev package-name
```

### Core Development Commands

```bash
# Run tests (TDD workflow)
uv run pytest tests/ -v                    # All tests
uv run pytest tests/unit/ -v               # Unit tests only
uv run pytest tests/integration/ -v        # Integration tests
uv run pytest tests/performance/ -v        # Performance benchmarks
uv run pytest tests/ -k "test_entropix"    # Specific test pattern

# Code quality
uv run ruff check .                        # Lint check
uv run ruff format .                       # Format code
uv run mypy .                              # Type checking
uv run pre-commit run --all-files          # Run all pre-commit hooks

# Performance testing
uv run pytest tests/performance/ --benchmark-only  # Benchmarks only
uv run pytest tests/stress/ --runslow             # Stress tests (slow)

# Modal deployment testing
uv run modal run deployments/dev.py               # Dev deployment
uv run modal run deployments/test.py              # Test deployment
```

### TDD Workflow Commands

```bash
# Watch and auto-run tests during development
uv run pytest tests/ --looponfail          # Re-run on changes
uv run pytest tests/unit/ -x --tb=short    # Stop on first failure

# Test-driven development cycle
uv run pytest tests/test_entropix.py::test_entropy_calculation -v
# Write minimal code to make test pass
uv run pytest tests/test_entropix.py::test_entropy_calculation -v
# Refactor and ensure tests still pass
```

## Core Objectives

1. **Implement State-of-the-Art Optimizations**
   - Entropix (entropy-based sampling and parallel CoT)
   - HeadInfer (memory-efficient inference with KV cache offloading)
   - MultiDecode (parallel token decoding)
   - OmniKV (dynamic context selection)

2. **Deploy on Modal Infrastructure**
   - Production-ready deployment patterns
   - Cost-effective development environments
   - Auto-scaling and monitoring

3. **Enable Autonomous Code Generation**
   - Optimized for coding tasks
   - Support for extended thinking modes
   - Integration with agent frameworks (crush/, opencode/)

## Project Structure

```
mogging-daario/
├── mogging_daario/              # Main package
│   ├── optimizations/           # Individual optimization modules
│   │   ├── entropix/           # Entropy-based sampling
│   │   ├── headinfer/          # Memory-efficient inference
│   │   ├── multidecode/        # Parallel decoding
│   │   └── omnikv/             # Dynamic context selection
│   ├── core/                   # Shared components
│   │   ├── model_loader.py     # Model loading utilities
│   │   ├── kv_cache.py         # Unified KV cache management
│   │   └── metrics.py          # Performance monitoring
│   └── modal/                  # Modal deployment code
├── tests/                      # Test suite (TDD approach)
│   ├── unit/                   # Unit tests for each component
│   ├── integration/            # Cross-optimization tests
│   ├── performance/            # Benchmarks and speed tests
│   ├── correctness/            # Output quality validation
│   └── stress/                 # Extreme context and load tests
├── deployments/                # Modal deployment configs
├── specs/                      # Detailed specifications
└── modal-examples/             # Modal platform reference examples
```

## Testing Philosophy & Patterns

### TDD Approach for LLM Optimizations

1. **Write test first** - Define expected behavior before implementation. Avoid mocks where possible, try to test your actual code paths, and avoid unnecessary edge case testing.
2. **Focus on small, testable components** - We aim for a modular microservice architecture to support our TDD-based workflow.
3. **Use functional programming and property testing where possible** - We use Hypothesis when available to validate code paths, write pure functions that avoid side effects, and create new data structures instead of mutating existing ones.
4. **Write code iteratively** - After adding failing tests to the test suite, write function and variable names only to start. Follow by writing signatures and docstrings for the functions, double check the data flow, consulting external models as needed, then write the source code last that satisfies the test conditions.
3. **Validate both performance AND correctness** - Speed gains must not degrade quality
4. **Test statistical significance** - Account for stochastic nature of LLM outputs

### Test Categories

#### Unit Tests (`tests/unit/`)

```python
# Test individual optimization components
def test_entropy_calculation():
    """Test entropy calculation with known distributions"""

def test_head_importance_scoring():
    """Test attention head importance scoring"""

def test_kv_cache_offload():
    """Test CPU-GPU memory transfers"""
```

#### Integration Tests (`tests/integration/`)

```python
# Test optimization combinations
def test_omnikv_headinfer_pipeline():
    """Test OmniKV + HeadInfer working together"""

def test_full_optimization_stack():
    """Test all optimizations composed together"""
```

#### Performance Tests (`tests/performance/`)

```python
# Benchmark speed improvements
@pytest.mark.benchmark
def test_throughput_improvement():
    """Validate 3x+ throughput improvement target"""

def test_memory_efficiency():
    """Validate 4M token context on consumer GPUs"""
```

#### Correctness Tests (`tests/correctness/`)

```python
# Ensure output quality is preserved
def test_output_consistency():
    """Compare optimized vs baseline model outputs"""

def test_generation_quality():
    """Validate perplexity and coherence metrics"""
```

## Key Technologies

- **Models**: Qwen3-Coder-480B (262k context), DeepCogito Cogito-v2-671B (128k context)
- **Infrastructure**: Modal (serverless GPU deployment)
- **Frameworks**: PyTorch, Transformers, vLLM, Flash Attention
- **Optimizations**: Custom inference optimization layers
- **Environment**: uv for Python package management

## Optimization Techniques

### 1. Entropix (Entropy-Based Sampling)

- Context-aware sampling using entropy and varentropy metrics
- Parallel Chain-of-Thought (CoT) decoding
- Adaptive temperature and sampling parameters
- Target: Improved generation quality and reasoning

### 2. HeadInfer (Memory-Efficient Inference)

- Head-wise KV cache offloading to CPU
- Dynamic attention head management
- Importance-based head selection
- Target: 4M token context on consumer GPUs

### 3. MultiDecode (Parallel Decoding)

- Multiple token position predictions
- Custom RoPE and attention masks
- Branch management and merging
- Target: Near-linear speedup for multi-path generation

### 4. OmniKV (Dynamic Context Selection)

- Inter-layer token importance similarity
- Full token retention with selective attention
- Dynamic context filtering
- Target: 3.5x context extension, 1.7x speedup

## Architecture Principles

### Modular Design

- Pluggable optimization components
- Unified interfaces for all optimizations
- Composable optimization pipeline
- Flexible configuration management

### Test-Driven Development

- Unit tests for each optimization component
- Integration tests for optimization combinations
- Performance benchmarks with statistical validation
- Correctness tests to ensure quality preservation

### Performance Focus

- Memory-efficient implementations
- GPU/CPU hybrid computation
- Parallel processing where possible
- Production-ready monitoring

### Integration Points

- Hook into attention layers
- Modify sampling logic
- Extend position encoding
- Unified KV cache interface

## Modal Development Patterns

### Local Development

```python
# Local testing with mocked Modal environment
@pytest.fixture
def mock_modal_app():
    with mock.patch('modal.App') as mock_app:
        yield mock_app

# Test Modal functions locally
def test_modal_inference_endpoint(mock_modal_app):
    result = inference_function.local("test prompt")
    assert len(result) > 0
```

### Deployment Testing

```bash
# Test deployment without consuming GPU credits
uv run modal run deployments/test.py --dry-run

# Deploy to Modal development environment
uv run modal deploy deployments/dev.py

# Run integration tests against deployed model
uv run pytest tests/integration/test_modal_deployment.py
```

## Deployment Strategy

### Development Environment

- 4-bit quantized models
- Single GPU deployment
- Reduced context windows
- Cost-optimized configuration

### Production Environment

- Full precision models (bf16)
- Multi-GPU tensor parallelism
- Maximum context support
- Auto-scaling and monitoring

### Modal-Specific Patterns

- Container image optimization
- Volume management for weights
- GPU selection strategies
- Blue-green deployment

## Development Guidelines

### Code Organization

1. Each optimization as a separate module in `mogging_daario/optimizations/`
2. Shared components in `mogging_daario/core/`
3. Clear interfaces between components
4. Comprehensive error handling and logging

### Testing Requirements

1. Unit tests for each optimization component (>90% coverage)
2. Integration tests for optimization combinations
3. Performance benchmarks with statistical significance
4. Correctness validation against baseline models
5. Stress testing with extreme contexts (4M+ tokens)

### Performance Targets

- 3x+ throughput improvement (combined optimizations)
- 4M token context support on consumer GPUs
- Sub-second cold starts on Modal
- Linear scaling with GPU count
- Memory usage <50% of baseline for equivalent context

## Key Success Metrics

1. **Throughput**: Tokens per second improvement over baseline
2. **Memory Efficiency**: Context length vs GPU memory usage
3. **Quality**: Maintained or improved generation quality (perplexity, BLEU)
4. **Reliability**: Production-ready stability under load
5. **Cost**: Optimized deployment costs on Modal infrastructure

## Important Constraints

- Must maintain model accuracy (no approximations that degrade quality)
- Compatible with existing Modal infrastructure patterns
- Support for both standard and extended-thinking modes
- Memory-efficient for cost-effective deployment
- Reproducible results for debugging and validation

## Integration Patterns

### Optimization Composition Order

1. OmniKV: Filter context first (reduces computation for downstream optimizations)
2. HeadInfer: Manage memory for filtered context
3. MultiDecode: Setup parallel generation paths
4. Entropix: Apply entropy-based sampling

### Shared Components

- Unified KV Cache management (`mogging_daario/core/kv_cache.py`)
- Importance scoring system (`mogging_daario/core/scoring.py`)
- Configuration management (`mogging_daario/core/config.py`)
- Performance monitoring (`mogging_daario/core/metrics.py`)

## Testing Philosophy

- **Evidence-based validation**: All optimizations validated with rigorous benchmarks
- **TDD workflow**: Tests written before implementation
- **Comprehensive coverage**: Unit, integration, performance, and correctness tests
- **Mock strategies**: Lightweight testing without expensive GPU operations
- **Statistical significance**: Account for stochastic nature of LLM outputs
- **Production simulation**: Stress tests that mirror real-world usage

## Modal Deployment Best Practices

1. Use spot instances for development testing
2. Implement health checks and monitoring endpoints
3. Volume management for efficient model weight loading
4. Dynamic GPU selection based on workload requirements
5. Proper container image layering for fast cold starts
6. Blue-green deployment strategies for zero-downtime updates

## Next Steps

1. Set up TDD development environment with uv
2. Implement individual optimizations (test-first approach)
3. Create unified optimization pipeline with comprehensive test coverage
4. Develop Modal deployment infrastructure
5. Monitor and optimize performance in production

Remember: The goal is maximum inference performance while maintaining quality and reliability for autonomous code generation use cases. All performance claims must be validated through rigorous testing.
