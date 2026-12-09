# Exercise 4. Powers and Oscillation

## Question
We need to analyze the behavior of the four sequences:
1. $a_n = \left(\dfrac{2}{3}\right)^n$
2. $b_n = \left(\dfrac{3}{2}\right)^n$
3. $c_n = (-1)^n$
4. $d_n = \dfrac{(-1)^n}{n}$

For each sequence, we must describe the type of behavior (convergence, divergence, monotonicity, boundedness, oscillation) and justify our answer.

## Solution

### 1. $a_n = \left(\dfrac{2}{3}\right)^n$
* **Behavior:** **Convergent to $0$** (strictly decreasing and bounded within $(0, 1)$).
* **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{2}{3}$. Because $|r| = \frac{2}{3} < 1$, each successive term is multiplied by a factor strictly less than $1$, causing the terms to shrink exponentially toward zero:
  $$\lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0$$

### 2. $b_n = \left(\dfrac{3}{2}\right)^n$
* **Behavior:** **Divergent to $+\infty$** (strictly increasing and unbounded above).
* **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{3}{2} > 1$. Writing $r = 1 + \frac{1}{2}$, Bernoulli's inequality gives $\left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}$, which grows without bound as $n \to \infty$:
  $$\lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty$$

### 3. $c_n = (-1)^n$
* **Behavior:** **Divergent by bounded oscillation** (neither converges to a finite number nor diverges to $\pm\infty$).
* **Justification:** The sequence alternates indefinitely between $-1$ and $1$: $-1, 1, -1, 1, \dots$. The subsequence of even-indexed terms $c_{2k} = (-1)^{2k} = 1$ converges to $1$, whereas the subsequence of odd-indexed terms $c_{2k-1} = (-1)^{2k-1} = -1$ converges to $-1$. Because two subsequences approach different limits ($1 \neq -1$), $\lim_{n \to \infty} (-1)^n$ does not exist.

### 4. $d_n = \dfrac{(-1)^n}{n}$
* **Behavior:** **Convergent to $0$ via damped oscillation** (alternating in sign while shrinking in magnitude).
* **Justification:** Although the sign alternates between positive and negative, the absolute distance from $0$ is $|d_n| = \frac{1}{n} \to 0$. Formally, for every $n \ge 1$:
  $$-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$$
  Since $\lim_{n \to \infty} \left(-\frac{1}{n}\right) = 0$ and $\lim_{n \to \infty} \frac{1}{n} = 0$, the Squeeze Theorem guarantees that:
  $$\lim_{n \to \infty} \frac{(-1)^n}{n} = 0$$

### Verification
Checking the first few terms ($n = 1, 2, 3, 4$) confirms each qualitative pattern:
* $a_n$: $0.667, \; 0.444, \; 0.296, \; 0.198 \to 0$.
* $b_n$: $1.500, \; 2.250, \; 3.375, \; 5.063 \to +\infty$.
* $c_n$: $-1, \; 1, \; -1, \; 1$ (constant amplitude $1$).
* $d_n$: $-1, \; 0.5, \; -0.333, \; 0.25 \to 0$ (shrinking amplitude).