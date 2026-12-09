# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question
We need to compute the function limit at infinity:
$$\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}$$
Then, we must compare the method with Exercise 1 and explain what changes and what stays the same when moving from a discrete sequence index $n$ to a continuous real variable $x$.

## Solution

### 1. Computing the Limit
Assuming $x > 0$ (since $x \to +\infty$), we divide both the numerator and the denominator by the highest power $x^2$:
$$\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \lim_{x \to \infty} \frac{3 - \dfrac{1}{x} + \dfrac{1}{x^2}}{5 + \dfrac{4}{x} - \dfrac{2}{x^2}}$$

Since $\lim_{x \to \infty} \frac{1}{x} = 0$ and $\lim_{x \to \infty} \frac{1}{x^2} = 0$, the limit laws give:
$$\frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5} \quad (\text{or } 0.6)$$

### 2. Comparison with Exercise 1: What Stays the Same vs. What Changes
* **What stays the same:**
  * The **algebraic technique** is identical: dividing top and bottom by the dominant power of the variable ($x^2$ here, $n^2$ in Exercise 1).
  * The **asymptotic mechanism** is identical: lower-degree terms vanish because $\frac{1}{x^k} \to 0$ for $k > 0$, so the limit equals the ratio of the leading coefficients ($\frac{3}{5}$).
  * The **basic limit laws** (sum, difference, product, and quotient rules) work in the exact same way.
* **What changes:**
  * The **domain** changes from discrete natural numbers $n \in \{1, 2, 3, \dots\}$ to continuous real numbers $x \in \mathbb{R}$ approaching $+\infty$ continuously rather than in integer jumps.
  * For functions of a real variable, one must also distinguish between **$x \to +\infty$** and **$x \to -\infty$** (which matters when odd powers or even roots like $\sqrt{x^2} = \vert{}x\vert{}$ appear, whereas sequences only tend to $+\infty$).

### Verification
Evaluating the function at $x = 1000$:
$$\frac{3(10^6) - 1000 + 1}{5(10^6) + 4000 - 2} = \frac{2999001}{5003998} \approx 0.59932 \approx 0.6 = \frac{3}{5}$$
This confirms our analytical limit.