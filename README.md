# BUG-MLFEM for 2D Reaction-Diffusion Equations

**Low-cost non-iterative Sylvester solvers for dynamical low-rank approximation of reaction-diffusion equations**

Joy Saha, Jun Yang, Peimeng Yin

📄 **Paper:** [arXiv:2610.18419](https://arxiv.org/abs/2610.18419) (math.NA, 2026)

> **Status:** code coming soon. It will be released in this repository under the MIT license.

## Summary

We combine dynamical low-rank approximation with a **basis-update & Galerkin (BUG)** integrator
and a **mass-lumped finite element method (MLFEM)** for reaction-diffusion equations.

Each implicit BUG step requires solving Sylvester equations, and standard Sylvester solvers cost
O(m³ + n³) per step. That cost is the main bottleneck. We develop low-cost, **non-iterative**
Sylvester solvers that exploit the sparse-by-small structure of the problem.

## Key contributions

- **Mass lumping** with Gauss-Lobatto quadrature gives diagonal, positive-definite mass matrices.
- **Theory:** a weighted dynamical low-rank approximation (WDLRA) within the Galerkin framework.
  It proves that BUG and MLFEM are equivalent on low-rank subspaces, which guarantees the implicit
  BUG steps are well-posed.
- **Dirichlet and Neumann boundary conditions:** diagonalizing the small r × r factor reduces the
  cost to **O((m + n) r²)** per step and storage to **O((m + n) r)**.
- **Periodic boundary conditions:** a rank-2 Sherman-Morrison-Woodbury update handles the
  wrap-around corner entries at negligible extra cost.

## Results

- **Up to 81× faster** than the full-rank solver
- Simulation time cut from **2–4 days to under 2 hours**
- First-order convergence in time and (k + 1)th-order convergence in space (discrete L² norm),
  where k is the polynomial degree
- Tested with Dirichlet, Neumann, and periodic boundary conditions

## Citation

```bibtex
@article{saha2026lowcost,
  title   = {Low-cost non-iterative Sylvester solvers for dynamical low-rank approximation of reaction-diffusion equations},
  author  = {Saha, Joy and Yang, Jun and Yin, Peimeng},
  journal = {arXiv preprint arXiv:2610.18419},
  year    = {2026}
}
```

## License

[MIT](LICENSE)
