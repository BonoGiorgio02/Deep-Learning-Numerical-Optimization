# Deep Learning Numerical Optimization

This repository contains the code for the test of convergence of unconstrained optimization problems using both **Nelder-Mead** and **Modified Newton** methods. The project analyzes the behavior of these algorithms on specific test functions, evaluating performance across different dimensions and implementation strategies (analytical derivatives vs. finite differences).

## 📄 Overview

The optimization methods are tested under the following dimensional constraints:
* **Nelder-Mead:** Performed with $n = 10, 25, 50$ dimensions.
* **Modified Newton:** Performed with $n = 10^3, 10^4, 10^5$ dimensions.

## 🚀 Methods

### 1. Nelder-Mead Method

A direct search method (zero-order) that does not require derivatives. It relies on a simplex of $n+1$ points which transforms based on the function values.

**Operations:**
* **Reflection:** $x_r = \bar{x} + \alpha(\bar{x} - x_h)$
* **Expansion:** $x_e = \bar{x} + \gamma(x_r - \bar{x})$
* **Contraction:** $x_c = \bar{x} + \rho(x_h - \bar{x})$
* **Reduction:** $x_i = x_l + \sigma(x_i - x_l), \forall i \neq l$

**Where:**
* $\bar{x}$ is the centroid of the simplex excluding the worst point $x_h$.
* $\alpha > 0$ (Reflection coefficient).
* $\gamma > 1$ (Expansion coefficient).
* $0 < \rho < 0.5$ (Contraction coefficient).
* $0 < \sigma < 1$ (Shrinkage coefficient).

The code includes a **Fine-tuning** procedure to select the best parameters for each function to reduce sensitivity to the starting point.

---

### 2. Modified Newton Method

The Modified Newton Method is a robust variant of the classical Newton's method. It utilizes second-order information (the Hessian matrix) but modifies it to ensure a **descent direction**, improving convergence when the Hessian is not positive definite.

**Update formula:**
$$x_{k+1} = x_k - \alpha_k H_k^{-1} \nabla f(x_k)$$

**Where:**
* $\nabla f(x_k)$ is the gradient of the function.
* $H_k$ is the Hessian matrix (possibly modified).
* $\alpha_k$ is the step size found through line search (Backtracking with Armijo rule).

**Hessian Modification:**
The modification is performed by adding a diagonal shift when the matrix is not positive definite:
$$H_k^{mod} = H_k + \mu I$$
with $\mu > 0$ chosen such that $H_k^{mod} \succ 0$ (positive definite).

**Implementation Details:**
* **Linear Solver:** Uses **Preconditioned Conjugate Gradient (PCG)** to solve the system efficiently.
* **Preconditioning:** Implements **Incomplete Cholesky Factorization** to accelerate convergence.
* **Sparsity:** The code exploits the sparse structure of the Hessian matrices (tridiagonal or block-diagonal) to handle dimensions up to $N=10^5$.

## 🧪 Test Functions

The methods are benchmarked on the following functions:

1.  **Rosenbrock Function** (Non-convex, tested in 2D).
2.  **Extended Freudenstein & Roth Function** (Block-diagonal Hessian structure).
3.  **Problem 75** (Scalable, tridiagonal Hessian).
4.  **Problem 76** (Scalable, tridiagonal Hessian).

## 📂 Repository Structure

The project is organized into specific folders for each method:

```text
├── Nelder-Mead__method/
│   ├── main.m             # Main execution script
│   ├── nelder.m           # Nelder-Mead algorithm logic
│   ├── tuning.m           # Parameter fine-tuning script
│   └── ...
├── modified_newton_method/
│   ├── main_modified_newton.m  # Main execution script
│   ├── modified_newton_bcktrck.m # Optimization logic
│   ├── findiff_gradf.m         # Finite differences implementation
│   └── ...
└── Report.pdf             # Detailed technical report