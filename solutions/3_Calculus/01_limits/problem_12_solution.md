# Exercise 12. Exponential Function Limit

## Question
We need to compute:
$$\lim_{x \to 0} (1 + 3x)^{1/x}$$
connect the result with the classical limit from Exercise 5, and show the appropriate variable transformation.

## Solution

### 1. Transforming the Expression to Connect with Exercise 5
Direct substitution of $x = 0$ produces the indeterminate form $1^\infty$. Recall from Exercise 5 that $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e$; extending this from discrete $n \to \infty$ to continuous $u \to 0$ (via $u = \frac{1}{t} \to 0$ as $t \to \pm\infty$) gives the continuous fundamental form:
$$\lim_{u \to 0} (1 + u)^{1/u} = e$$

To match this exact pattern with $u = 3x$, we rewrite the exponent $\frac{1}{x}$ as $\frac{3}{3x}$:
$$\lim_{x \to 0} (1 + 3x)^{1/x} = \lim_{x \to 0} \left[(1 + 3x)^{\frac{1}{3x}}\right]^3$$

Let $u = 3x$. As $x \to 0$ (with $x \neq 0$), we have $u \to 0$ (with $u \neq 0$). Since the cubing function $g(y) = y^3$ is continuous everywhere, we can pass the limit inside the power:
$$\lim_{x \to 0} \left[(1 + 3x)^{\frac{1}{3x}}\right]^3 = \left[\lim_{u \to 0} (1 + u)^{1/u}\right]^3 = e^3$$

### Verification
Using natural logarithms and continuity of $\exp$: $\ln\big((1 + 3x)^{1/x}\big) = \frac{\ln(1 + 3x)}{x} = 3 \cdot \frac{\ln(1 + 3x) - \ln(1)}{3x} \to 3 \cdot \left.\frac{d}{du}\ln(1+u)\right\vert{}_{u=0} = 3(1) = 3$, so $(1 + 3x)^{1/x} = e^{\ln((1+3x)^{1/x})} \to e^3 \approx 20.0855$. At $x = 0.001$, $(1.003)^{1000} \approx 20.055$, confirming $e^3$.