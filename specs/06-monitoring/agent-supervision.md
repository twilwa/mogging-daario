# Agent Supervision Specification

## Overview
Monitoring and termination criteria for autonomous codegen agents.

## Agent Lifecycle

### 1. Initialization
```python
class Agent:
    def __init__(self, task_spec: str, context: Dict):
        self.task_spec = task_spec
        self.start_time = time.time()
        self.checkpoints = []
        self.test_results = []
        self.deviation_score = 0.0
```

### 2. Progress Monitoring

#### Checkpoints
Agents must reach checkpoints to demonstrate progress:

```python
CHECKPOINTS = {
    "setup": {"timeout": 300, "required_files": ["__init__.py", "config.py"]},
    "implementation": {"timeout": 3600, "required_tests": ["test_basic.py"]},
    "integration": {"timeout": 1800, "required_tests": ["test_integration.py"]},
    "optimization": {"timeout": 1200, "metrics": ["throughput", "memory"]}
}
```

#### Progress Indicators
- Files created/modified
- Tests written and passing
- Documentation updated
- Metrics improving

### 3. Deviation Detection

#### Spec Adherence
```python
class SpecAdherenceMonitor:
    def check_implementation(self, code: str, spec: Dict) -> float:
        """Return deviation score 0.0 (perfect) to 1.0 (complete deviation)"""
        
        violations = []
        
        # Check required interfaces
        for interface in spec["required_interfaces"]:
            if interface not in code:
                violations.append(f"Missing interface: {interface}")
        
        # Check prohibited patterns
        for pattern in spec["prohibited_patterns"]:
            if pattern in code:
                violations.append(f"Prohibited pattern: {pattern}")
                
        return len(violations) / (len(spec["required_interfaces"]) + 
                                  len(spec["prohibited_patterns"]))
```

#### Test Compliance
```python
def monitor_test_results(test_output: str) -> Dict:
    return {
        "passed": count_passed(test_output),
        "failed": count_failed(test_output),
        "coverage": extract_coverage(test_output),
        "performance": extract_metrics(test_output)
    }
```

## Termination Criteria

### 1. Success Conditions
- All required tests passing
- Performance targets met
- Documentation complete
- No spec violations

### 2. Failure Conditions

#### Hard Failures (Immediate Termination)
```python
HARD_FAILURES = [
    "ModuleNotFoundError",  # Missing dependencies
    "SyntaxError",          # Invalid Python
    "MemoryError",          # OOM
    "KeyboardInterrupt",    # Manual stop
    "CUDA out of memory",   # GPU OOM
]
```

#### Soft Failures (Strike System)
```python
class StrikeMonitor:
    def __init__(self, max_strikes: int = 3):
        self.strikes = 0
        self.max_strikes = max_strikes
        
    def add_strike(self, reason: str):
        self.strikes += 1
        if self.strikes >= self.max_strikes:
            return "TERMINATE"
        return f"WARNING: Strike {self.strikes}/{self.max_strikes} - {reason}"
```

Strike reasons:
- Test failure after 3 attempts
- Deviation score > 0.5
- No progress for 30 minutes
- Circular implementation (repeating same errors)

### 3. Resource Limits

```python
RESOURCE_LIMITS = {
    "max_runtime": 4 * 3600,      # 4 hours total
    "max_memory": 100 * 1024**3,  # 100 GB
    "max_disk": 500 * 1024**3,    # 500 GB  
    "max_api_calls": 10000,       # External API calls
}
```

## Debrief Generation

### Required Sections
```markdown
# Agent Debrief - [Task Name] - [Timestamp]

## Summary
- Task: [What was attempted]
- Outcome: [Success/Failure/Partial]
- Runtime: [Duration]

## Accomplishments
- [List what was successfully implemented]
- [Include test results and metrics]

## Challenges
- [Technical obstacles encountered]
- [Specification ambiguities]
- [Resource constraints]

## Discoveries
- [New patterns or approaches found]
- [Optimization opportunities]
- [Integration insights]

## Spec Updates Needed
- [Clarifications required]
- [Additional constraints discovered]
- [New best practices]

## Recommendations for Next Agent
- [Starting point]
- [Approaches to try/avoid]
- [Key focus areas]
```

### Debrief Processing
```python
class DebriefProcessor:
    def extract_learnings(self, debrief: str) -> Dict:
        return {
            "spec_updates": extract_spec_updates(debrief),
            "new_patterns": extract_patterns(debrief),
            "constraints": extract_constraints(debrief),
            "avoid_list": extract_failures(debrief)
        }
    
    def update_specs(self, spec_path: str, learnings: Dict):
        # Append discoveries to spec
        # Add new constraints
        # Update best practices
```

## Monitoring Dashboard

### Real-time Metrics
```python
@app.function()
def agent_dashboard():
    return {
        "agent_id": current_agent.id,
        "task": current_agent.task,
        "status": current_agent.status,
        "progress": current_agent.progress_percent,
        "strikes": current_agent.strikes,
        "metrics": {
            "files_created": len(current_agent.files),
            "tests_passing": current_agent.test_stats["passed"],
            "deviation_score": current_agent.deviation_score,
            "time_remaining": current_agent.time_limit - current_agent.runtime
        }
    }
```

### Historical Analysis
- Success rate by task type
- Common failure patterns
- Average time to completion
- Spec evolution over time

## Expected Outcomes
- Agents run autonomously for hours
- Clear termination reasons
- Valuable debriefs for continuous improvement
- Steadily improving success rates