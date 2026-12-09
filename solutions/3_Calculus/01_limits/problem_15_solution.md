# Exercise 15. Observation Versus Proof

## Question
We need to choose one sequence and one function from this problem set, then:
1. Compute several values of the sequence for increasingly large $n$.
2. Prepare a table of values for the function with arguments approaching the limit point from both the left and the right.
3. Sketch the behavior of both objects.
4. Compare the numerical observations with the analytical results and explain why a finite number of calculations or a sketch does not constitute a proof that a limit exists.

## Solution

### 1. Chosen Sequence: $a_n = \sqrt{n^2 + 5n} - n$ (from Exercise 3)
* **Numerical Values for Increasing $n$:**
  * $n = 1$: $a_1 = \sqrt{6} - 1 \approx 1.4495$
  * $n = 10$: $a_{10} = \sqrt{150} - 10 \approx 2.2474$
  * $n = 100$: $a_{100} = \sqrt{10500} - 100 \approx 2.4695$
  * $n = 1000$: $a_{1000} = \sqrt{1005000} - 1000 \approx 2.4969$
  * $n = 10000$: $a_{10000} = \sqrt{100050000} - 10000 \approx 2.4997$
* **Sketch of Sequence Behavior:**
```text
  a_n
   ^
2.5+ - - - - - - - - - * - - - * - - - * - (limit L = 2.5)
   |             *
   |       *
1.5+ *
   +---+---+-----+-----+-------+-------+---> n
   0   1   10   100   1000   10000
```

### 2. Chosen Function: $f(x) = \dfrac{x^2 - 4x + 3}{x - 3}$ as $x \to 3$ (from Exercise 7)
* **Table of Values Approaching $x = 3$ from Left and Right:**

| $x$ (Left of $3$) | $f(x)$ | $x$ (Right of $3$) | $f(x)$ |
| :---: | :---: | :---: | :---: |
| $2.9$ | $1.9$ | $3.1$ | $2.1$ |
| $2.99$ | $1.99$ | $3.01$ | $2.01$ |
| $2.999$ | $1.999$ | $3.001$ | $2.001$ |

* **Sketch of Function Behavior:**
```text
    y
    ^         /
  2 + - - - o - - (removable hole at (3, 2))
    |     / :
    |   /   :
  --+--/----+-----> x
    0 1     3
```

### 3. Comparison with Analytical Results and Why Observation Is Not a Proof
* **Comparison:** In Exercise 3, the conjugate transformation proved analytically that $\lim_{n \to \infty} a_n = \frac{5}{2} = 2.5$, matching the upward trend $1.4495 \to 2.4997$. In Exercise 7, algebraic factoring proved that $\lim_{x \to 3} f(x) = 2$, matching the two-sided approach $1.999 \leftarrow 2 \rightarrow 2.001$ around the hole at $x = 3$.
* **Why Finite Calculations or a Sketch Do Not Constitute a Proof:**
  1. **Infinitely many uninspected points remain:** A limit requires that $|a_n - L| < \varepsilon$ for **all** $n > N$ (or $|f(x) - L| < \varepsilon$ for **all** $x$ in an entire punctured interval $0 < |x - x_0| < \delta$). A finite table only tests isolated points; a sequence or function could appear to approach $2$ for the first million sampled points and then jump, oscillate wildly, or blow up closer to the target.
  2. **Finite visual resolution:** Any hand-drawn or computer-plotted sketch has finite pixel/line thickness and cannot distinguish between a curve smoothly approaching $L = 2$ and one oscillating with microscopic amplitude $10^{-12}$ around $2$, or between a single removable point discontinuity and an interval of missing points. Only a deductive algebraic argument covering all $n > N$ or all $0 < |x - x_0| < \delta$ guarantees the limit exists.

### Verification
Checking the analytical error formulas confirms why the tables behave so smoothly:
* For $a_n$: $2.5 - a_n = \frac{25}{4(\sqrt{n^2 + 5n} + n + 2.5)} \approx \frac{25}{8n}$, which shrinks inversely with $n$.
* For $f(x)$ ($x \neq 3$): $|f(x) - 2| = |(x - 1) - 2| = |x - 3|$, so the output distance equals the exact input distance from $3$.