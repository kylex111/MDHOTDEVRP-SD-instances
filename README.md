# MDHOTDEVRP-SD Benchmark Instances

This repository provides the benchmark instance files used in the computational experiments of the manuscript:

**A Two-Stage Multi-Objective Approach for the Multi-Depot Half-Open Time-Dependent Electric Vehicle Routing Problem with Stochastic Demand**

The instances are adapted from the Solomon benchmark instances for vehicle routing with time windows:
https://www.sintef.no/projectweb/top/vrptw/solomon-benchmark/

## File Format

Each instance file is provided as a `.txt` file. The columns are:

| Column | Description |
|---|---|
| `StringID` | Node identifier |
| `Type` | Node type |
| `x` | x-coordinate |
| `y` | y-coordinate |
| `demand` | Customer demand |
| `ReadyTime` | Earliest service time |
| `DueDate` | Latest service time |
| `ServiceTime` | Service duration |

The `Type` column uses the following labels:

| Type | Meaning |
|---|---|
| `c` | Customer |
| `d` | Depot |
| `f` | Charging station |

## Instance Files

The repository contains the following 26 instance files:

```text
c103_21.txt
c105_21.txt
c106_21.txt
c108_21.txt
c109_21.txt
c203_21.txt
c205_21.txt
c206_21.txt
c208_21.txt

r103_21.txt
r105_21.txt
r106_21.txt
r108_21.txt
r203_21.txt
r205_21.txt
r206_21.txt
r208_21.txt
r109_21.txt

rc103_21.txt
rc105_21.txt
rc106_21.txt
rc108_21.txt
rc203_21.txt
rc205_21.txt
rc206_21.txt
rc208_21.txt
```

The prefixes `c`, `r`, and `rc` denote clustered, random, and mixed customer distributions, respectively.

## Mapping Between Instances and Experiments

The instance files are used in the manuscript experiments as follows.

### Comparative Results

The comparison between GBGA-MOVNS and the baseline multi-objective algorithms uses:

```text
c103_21.txt
r103_21.txt
rc103_21.txt
c203_21.txt
r203_21.txt
rc203_21.txt
```

### Initialization and MOVNS Ablation Study

The ablation study on GBGA initialization and MOVNS refinement uses the same six instances:

```text
c103_21.txt
r103_21.txt
rc103_21.txt
c203_21.txt
r203_21.txt
rc203_21.txt
```

### Scenario Reduction Analysis

The scenario-reduction analysis uses:

```text
c105_21.txt
r105_21.txt
rc105_21.txt
c205_21.txt
r205_21.txt
rc205_21.txt
```

For these instances, the original 100-scenario set is reduced to 5, 10, 20, and 50 representative scenarios using the Fast Forward Selection procedure. The 100-scenario case is used as the unreduced benchmark.

### VND Search-Order Ablation Study

The VND search-order ablation study uses:

```text
c106_21.txt
r106_21.txt
rc106_21.txt
c206_21.txt
r206_21.txt
rc206_21.txt
```

These instances are used to compare RA-first, Cost-first, alternating, RA-only, and Cost-only refinement orders.

### Demand-Variability Sensitivity Analysis

The sensitivity analysis with respect to the standard deviation ratio uses:

```text
c108_21.txt
r108_21.txt
rc108_21.txt
c208_21.txt
r208_21.txt
rc208_21.txt
```

In the manuscript, the results are grouped by instance type:

| Instance type | Instance files |
|---|---|
| C-type | `c108_21.txt`, `c208_21.txt` |
| R-type | `r108_21.txt`, `r208_21.txt` |
| RC-type | `rc108_21.txt`, `rc208_21.txt` |

The tested standard deviation ratios are:

```text
0.1, 0.2, 0.3, 0.4, 0.5, 0.6
```

### RA-Threshold Sensitivity Analysis

The sensitivity analysis of the RA-related charging thresholds uses:

```text
c109_21.txt
r109_21.txt
rc108_21.txt
```

These instances are used to evaluate different combinations of:

```text
(RA_safe, RA_risk)
```

over the feasible region:

```text
0 <= RA_safe < RA_risk <= 1
```

with a step size of 0.1.

## Notes on Stochastic Demand

Customer demand is treated as stochastic in the manuscript. The deterministic demand values in the instance files are used as the mean demand values. Demand scenarios are generated according to the stochastic demand assumptions described in the manuscript.

Unless otherwise specified, the main computational experiments use reduced 10-scenario sets.
