# Numera

**Solve Smarter. Understand Every Step.**

Numera is a browser-based numerical computing workspace designed to solve ordinary differential equation (ODE) initial-value problems and rectangular elliptic partial differential equation (PDE) boundary-value problems.

It combines numerical computation, step-by-step results, visualization, and numerical verification in a responsive interface.

## What Can Numera Solve?

### Ordinary Differential Equations (ODEs)

Numera provides several numerical methods for solving first-order initial-value problems:

- Forward Euler Method
- Modified Euler (Heun) Method
- Explicit Midpoint Runge–Kutta (RK2)
- Classical Runge–Kutta (RK4)
- Taylor Series Method (orders 2–8)

### Partial Differential Equations (PDEs)

Numera supports rectangular elliptic Poisson and Laplace problems using:

- Five-point finite-difference discretization
- Independent uniform grid spacing in both directions
- Dirichlet boundary conditions
- Gauss–Seidel iterative solver
- Residual-based convergence monitoring

## Key Features

- Step-by-step numerical calculations.
- Detailed iteration tables.
- Solution plots and grid visualization.
- Numerical residual diagnostics.
- CSV export.
- Browser print-to-PDF.
- Light and dark themes.
- Responsive layouts for desktop, tablet, and mobile.
- Local calculation history.

## Technology Stack

- React
- JavaScript (ES Modules)
- Vite
- Math.js
- Playwright

## Architecture

Numera is designed as a client-side application.

All numerical calculations run directly in the visitor's browser. No backend server, user account, remote database, or server-side calculation API is required.

Calculation history and theme preferences are stored locally using browser localStorage.

## Getting Started

Visit the live application:

[Numera – Live Website](https://abdelrhman-elmsawy.github.io/Numera/)

To run the project locally, see the Development and Testing documentation.

## Project Documentation

- [Numerical Methods](Numerical-Methods)
- [PDE Solver](PDE-Solver)
- [Development and Testing](Development-and-Testing)

## License

Numera is licensed under the MIT License.

See the [LICENSE](https://github.com/abdelrhman-elmsawy/Numera/blob/main/LICENSE) file for details.

## Repository

[GitHub Repository](https://github.com/abdelrhman-elmsawy/Numera)