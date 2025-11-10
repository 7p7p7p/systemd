# CPUAffinitySMT Implementation Summary

## Overview
This implementation adds a new `CPUAffinitySMT` boolean configuration option to systemd unit files that validates whether all CPUs specified in `CPUAffinity` are SMT (Simultaneous Multithreading) siblings.

## Files Modified

### Core Implementation
1. **src/core/execute.h**
   - Added `bool cpu_affinity_smt` field to `ExecContext` structure

2. **src/shared/cpu-set-util.h**
   - Added `cpu_set_are_smt_siblings()` function declaration

3. **src/shared/cpu-set-util.c**
   - Added `read_cpu_topology_file()` helper function
   - Added `cpu_set_are_smt_siblings()` implementation that reads `/sys/devices/system/cpu/cpu*/topology/thread_siblings_list`

4. **src/core/load-fragment.h**
   - Added `config_parse_exec_cpu_affinity_smt()` function declaration

5. **src/core/load-fragment.c**
   - Modified `config_parse_exec_cpu_affinity()` to validate SMT siblings when `cpu_affinity_smt` is true
   - Added `config_parse_exec_cpu_affinity_smt()` parser function

6. **src/core/load-fragment-gperf.gperf.in**
   - Added `CPUAffinitySMT` configuration option mapping

### Serialization Support
7. **src/core/execute-serialize.c**
   - Added serialization and deserialization for `cpu_affinity_smt` field

### Tests
8. **test/test-execute/exec-cpuaffinitysmt.service**
   - Test service with valid SMT configuration

9. **test/test-execute/exec-cpuaffinitysmt-fail.service**
   - Test service that should fail with invalid SMT configuration

10. **src/test/test-cpu-set-util.c**
    - Added test for `cpu_set_are_smt_siblings()` function

## Usage

### Unit File Configuration
```ini
[Service]
CPUAffinity=0,1
CPUAffinitySMT=true
```

### Behavior
- `CPUAffinitySMT=false` (default): No SMT validation, existing behavior
- `CPUAffinitySMT=true`: Validates that all CPUs in `CPUAffinity` are SMT siblings
- If validation fails, the unit fails to load with an error

### SMT Sibling Detection
The implementation reads `/sys/devices/system/cpu/cpu*/topology/thread_siblings_list` to determine which cores are SMT siblings. If topology information is unavailable, it assumes no SMT (each core is its own sibling).

### Error Handling
- Configuration parsing errors are logged and cause unit load failure
- Missing topology files are handled gracefully (assumes no SMT)
- Invalid CPU specifications follow existing systemd error handling patterns

## Benefits
1. **Hardware Abstraction**: Unit files work across different CPU topologies
2. **Performance Optimization**: Ensures optimal cache locality for multi-core services
3. **Configuration Validation**: Prevents misconfiguration of CPU affinity
4. **Backwards Compatibility**: Existing configurations continue to work unchanged

## Implementation Notes
- The feature is opt-in via the `CPUAffinitySMT=true` setting
- Follows systemd's existing configuration parsing patterns
- Integrates with existing CPU affinity infrastructure
- Supports serialization for daemon reloads and service management