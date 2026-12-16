# Elliptic PDE Solver

Numera includes a numerical solver for rectangular elliptic Poisson and Laplace boundary-value problems.

## 1. Supported Equation

The supported equation is:

$$
u_{xx}+u_{yy}=f(x,y)
$$

The solver operates on rectangular computational domains.

## 2. Boundary Conditions

Numera currently supports Dirichlet boundary conditions on all four edges of the rectangular domain.

The boundary values remain fixed throughout the iterative solution process.

## 3. Grid Discretization

The rectangular domain uses uniform grid spacing in each coordinate direction.

The horizontal and vertical spacings are represented by:

- \(\Delta x\)
- \(\Delta y\)

The five-point finite-difference approximation at an interior node is:

$$
\frac{u_E-2u_C+u_W}{\Delta x^2}
+
\frac{u_N-2u_C+u_S}{\Delta y^2}
=f_{ij}
$$

Where:

- \(u_C\): Current center node.
- \(u_E\): East neighbor.
- \(u_W\): West neighbor.
- \(u_N\): North neighbor.
- \(u_S\): South neighbor.

## 4. Gauss–Seidel Iteration

The resulting linear system is solved using lexicographic Gauss–Seidel iteration.

The interior-node update is based on:

$$
u_C=
\frac{
\frac{u_E+u_W}{\Delta x^2}
+
\frac{u_N+u_S}{\Delta y^2}
-f_{ij}
}{
\frac{2}{\Delta x^2}+\frac{2}{\Delta y^2}
}
$$

Updated values are used immediately during each sweep.

Boundary nodes remain fixed.

## 5. Convergence Monitoring

Numera monitors the maximum absolute discrete PDE residual over all interior nodes.

The solver declares convergence only when:

$$
\max_{i,j}|R_{ij}|\leq \text{Tolerance}
$$

It also reports:

- Maximum update between successive sweeps.
- Iteration count.
- Maximum discrete residual.

An iteration limit is used to prevent endless iteration.

## 6. Visualization and Results

The PDE interface provides:

- Two-dimensional grid visualization.
- Interior-node values.
- Iteration information.
- Residual diagnostics.

## 7. Current Limitations

The current implementation does not support:

- General variable-coefficient elliptic operators.
- Mixed derivative terms.
- Neumann boundary conditions.
- Robin boundary conditions.
- Irregular computational domains.
- Adaptive meshes.

A small discrete residual indicates that the discrete grid equations have been solved to the requested tolerance. It does not automatically provide an error bound for the continuous PDE solution.

Mesh refinement and comparison with known or manufactured solutions remain important.

## 8. Verification

The regression suite includes manufactured solutions:

$$
u(x,y)=x^2+y^2
$$

and

$$
u(x,y)=x^2-y^2
$$

It also tests a smooth sine-product Poisson solution and checks error reduction under grid refinement.

Additional tests verify residual-based convergence, iteration-limit reporting, and incompatible corner boundary data.