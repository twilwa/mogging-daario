# Project Goals and Overview

## Mission
Implement state-of-the-art LLM inference optimizations to achieve maximum performance on Modal deployment infrastructure.

## Target Models
- **Qwen3-Coder-480B-A35B-Instruct**: 480B MoE with 35B active, 262k context
- **DeepCogito Cogito-v2-preview-671B-MoE**: 671B MoE with 67B active, 128k context
- Additional models as specified in modelcards/

## Optimization Techniques

### 1. Entropix (Entropy-Based Sampling)
- Context-aware sampling using entropy and varentropy metrics
- Parallel CoT decoding capabilities
- Target: Improved generation quality and reasoning

### 2. HeadInfer (Memory-Efficient Inference)
- Head-wise KV cache offloading
- Dynamic attention head management
- Target: 4M token context on consumer GPUs

### 3. MultiDecode (Parallel Decoding)
- Multiple token position predictions
- Custom RoPE and attention masks
- Target: Near-linear speedup for multi-path generation

### 4. OmniKV (Dynamic Context Selection)
- Inter-layer token importance similarity
- Full token retention with selective attention
- Target: 3.5x context extension, 1.7x speedup

## Success Criteria
1. Successful integration of all optimization techniques
2. Deployment on Modal with production-ready performance
3. Comprehensive test coverage and monitoring
4. Documentation of learnings and best practices

## Constraints
- Must maintain model accuracy (no approximations that degrade quality)
- Compatible with existing Modal infrastructure
- Support for both standard and extended-thinking modes
- Memory-efficient for cost-effective deployment