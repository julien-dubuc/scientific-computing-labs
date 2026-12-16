# Scientific Computing Labs

![Scientific Computing Labs](calcul-scientifique.webp)

Interactive summary of five numerical methods labs I did at SeaTech (Université de Toulon, 2025). Each method was implemented in MATLAB and compared with the exact solution. The page shows how each method behaves and lets you change its parameters live.

**Live page:** https://julien-dubuc.github.io/scientific-computing-labs/

## Labs

### 1. Fixed-point method
Root of f(x) = x − e^(−x) on [0, 1] using the iteration x(n+1) = φ(x(n)) with φ_α(x) = x − α·f(x). The choice of α controls the convergence speed. Around α ≈ 0.638 the method converges in 3 iterations to x* ≈ 0.567143.

### 2. Polynomial interpolation
Lagrange and Newton (divided differences) interpolation of 1/(1 + x²) on [−5, 5]. With equally spaced nodes, adding points makes the error worse near the edges (Runge's phenomenon). Chebyshev nodes fix it.

### 3. Numerical integration
Composite quadrature rules (left and right rectangles, midpoint, trapezoidal, Simpson), plus a custom rule, tested on several functions. Simpson's order-4 accuracy would take more than 800,000 rectangles to match. On a discontinuous function, the highest-order method is not always the most accurate.

### 4. Numerical methods for ODEs
Explicit and implicit Euler on x' = −λx with λ = 10, compared with the exact solution and a custom scheme. Explicit Euler becomes unstable once Δt > 2/λ, while implicit Euler stays stable for any step.

### 5. Finite differences for the transport equation
Upwind, downwind, centred and Lax-Wendroff schemes for ∂u/∂t + c·∂u/∂x = 0. The lab covers consistency, stability, the CFL condition, numerical diffusion and dispersion.

## Interactive figures

- Cobweb diagram with an α slider and a live iteration count
- Runge's phenomenon with a node-count slider and an equispaced/Chebyshev switch
- Quadrature rules drawn under e^x with the live error
- Explicit and implicit Euler with a time-step slider
- Transported square wave for each finite-difference scheme, with a CFL slider

## Files

```
index.html                single-file page (HTML, CSS, vanilla JS, canvas)
calcul-scientifique.webp  cover image
```

No build step and no dependencies. Open `index.html` in a browser. Fonts load from jsDelivr.

## Author

Julien Dubuc, SYSMER engineering student at SeaTech, Université de Toulon
