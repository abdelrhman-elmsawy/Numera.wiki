# Numerical Methods

This page documents the numerical algorithms currently implemented in Numera.

## 1. Ordinary Differential Equations

Numera solves scalar first-order initial-value problems of the form:

$$
y'(x)=f(x,y), \qquad y(x_0)=y_0
$$

The requested signed step size is used. The final step is shortened when necessary to reach the requested endpoint exactly.

### Forward Euler Method

**Global order:** 1

$$
y_{n+1}=y_n+h f(x_n,y_n)
$$

The Forward Euler method estimates the next solution value using the derivative at the beginning of each step.

### Modified Euler (Heun) Method

**Global order:** 2

Predictor:

$$
y^*_{n+1}=y_n+h f(x_n,y_n)
$$

Corrector:

$$
y_{n+1}=y_n+\frac{h}{2}
\left[f(x_n,y_n)+f(x_{n+1},y^*_{n+1})\right]
$$

This method averages the initial and predicted endpoint slopes.

### Explicit Midpoint Runge–Kutta (RK2)

**Global order:** 2

$$
k_1=h f(x_n,y_n)
$$

$$
k_2=h f\left(x_n+\frac{h}{2},y_n+\frac{k_1}{2}\right)
$$

$$
y_{n+1}=y_n+k_2
$$

The midpoint method evaluates the slope at the midpoint of the step.

### Classical Runge–Kutta (RK4)

**Global order:** 4

$$
k_1=h f(x_n,y_n)
$$

$$
k_2=h f\left(x_n+\frac{h}{2},y_n+\frac{k_1}{2}\right)
$$

$$
k_3=h f\left(x_n+\frac{h}{2},y_n+\frac{k_2}{2}\right)
$$

$$
k_4=h f(x_n+h,y_n+k_3)
$$

The update is:

$$
y_{n+1}=y_n+\frac{k_1+2k_2+2k_3+k_4}{6}
$$

RK4 combines four slope evaluations to achieve fourth-order global accuracy under suitable smoothness assumptions.

### Taylor Series Method

**Selectable order:** 2–8

The Taylor method uses derivatives of the solution to approximate the next value.

Total derivatives along the solution are generated using:

$$
Dg=\frac{\partial g}{\partial x}
+f\frac{\partial g}{\partial y}
$$

Starting with:

$$
y^{(1)}=f
$$

Higher derivatives are generated recursively:

$$
y^{(r+1)}=D(y^{(r)})
$$

The numerical update is:

$$
y_{n+1}=y_n+
\sum_{r=1}^{p}\frac{h^r}{r!}y^{(r)}(x_n,y_n)
$$

where \(p\) is the selected Taylor order.

**Important:** Taylor mode requires a sufficiently smooth right-hand side. Discontinuities, non-differentiable points, singular derivatives, and rapid growth may make the approximation inaccurate or invalid.

## 2. Numerical Considerations

Numerical results depend on the selected method, step size, and properties of the differential equation.

Users should consider:

- Step-size sensitivity.
- Expected convergence order.
- Smoothness of the right-hand side.
- Forward and backward integration behavior.
- Whether the requested interval is reached exactly.

Passing numerical tests does not guarantee that every user-supplied problem is well-conditioned or that every approximation is accurate.

## 3. Verification

The numerical regression tests include:

- Exact recurrences for explicit ODE methods.
- Step-halving convergence-order checks.
- Non-autonomous Taylor derivative tests.
- Backward integration.
- Exact endpoint handling.
- Non-divisible final steps.

See the Development and Testing page for the verification strategy.

## References

- Kendall E. Atkinson, Weimin Han, and David E. Stewart, *Numerical Solution of Ordinary Differential Equations*.
- Uri M. Ascher, *Numerical ODEs*, University of British Columbia course notes.