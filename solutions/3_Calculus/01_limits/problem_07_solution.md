# Exercise 7. Limit at a Point and Canceling a Factor

## Question
We need to compute:
$$\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3}$$
and explain why the value of the function at $x = 3$ is not needed to compute the limit.

## Solution

### 1. Computing the Limit
Direct substitution of $x = 3$ produces the indeterminate form $\frac{3^2 - 4(3) + 3}{3 - 3} = \frac{0}{0}$. Factoring the quadratic numerator gives:
$$x^2 - 4x + 3 = (x - 1)(x - 3)$$

For all $x \neq 3$, the denominator $x - 3$ is non-zero, so we can cancel the common factor $(x - 3)$:
$$\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = \lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3} = \lim_{x \to 3} (x - 1) = 3 - 1 = 2$$

### 2. Why the Function Value at $x = 3$ Is Not Needed
By the formal definition of a limit at a point $x_0 = 3$, $\lim_{x \to 3} f(x) = L$ depends **exclusively** on the values of $f(x)$ for $x$ in a punctured neighborhood of $3$ (i.e., $0 < |x - 3| < \delta$, where **$x \neq 3$**). What happens at the exact point $x = 3$ itself—whether $f(3)$ is undefined (as here, leaving a removable hole at $(3, 2)$) or assigned a different value—has zero effect on the limit. Because $x \neq 3$ throughout the limiting process, $x - 3 \neq 0$, making the algebraic cancellation $\frac{x - 3}{x - 3} = 1$ completely legitimate.

### Verification
Testing values of $x$ immediately to the left and right of $3$:
* At $x = 2.99$: $\frac{(2.99)^2 - 4(2.99) + 3}{2.99 - 3} = \frac{-0.0199}{-0.01} = 1.99$.
* At $x = 3.01$: $\frac{(3.01)^2 - 4(3.01) + 3}{3.01 - 3} = \frac{0.0201}{0.01} = 2.01$.
  Both sides approach $2$, confirming our result.