# CLAUDE.md

## What this is
Reference implementation of DRPM, "Probabilistic Degeneracy Detection for Point-to-Plane Error Minimization"
(Hatleskog and Alexis, RA-L 2024, arXiv 2410.10784). A single C++14/Eigen/Boost header plus an example with bundled data.

- `src/degeneracy.h`: `ComputeNoiseEstimate` (eqs. 13-19), `ComputeSignalToNoiseProbabilities` (eq. 20),
  `SolveWithSnrProbabilities` (eq. 24), `EstimateNormal` (eqs. 30-35).
- `src/example.cpp`: Hessian, noise estimate and probabilities for the points in `src/data.h`.
- `src/data.h`: 120 points and normals, weights, and reference outputs that the example does not compare.

The odometry system of the paper (CompSLAM/LOAM with a GTSAM smoother) is not in the repository.

## Build and run
    docker build -t drpm .
    docker run --rm drpm

## Notes for users of the header
- Include `<vector>`, `<iostream>` and `<tuple>` first. There is no include guard.
- Call `EstimateNormal<N, double>(...)` with explicit arguments: `N` is not deduced, and `float` does not compile.
- Weights are the squared weights `w_i^2`. Points, normals and covariances must be in one frame.

## Replication files (`docker/`)
- `Dockerfile.demo`: on top of the authors' image; `run_demo.sh` is the default command (1 minute).
- `test_reference.cpp`: the header against the reference numbers in `data.h`.
- `test_monte_carlo.cpp`, `test_normals.cpp`: our Monte Carlo checks.
- `read_tunnel.py`, `tunnel_odometry.cpp`, `evaluate_tunnel.py`, `run_tunnel.sh`: a stand-in odometry on the public tunnel
  bag of the paper's experiment 4 (3.5 GB download, about 10 minutes).
