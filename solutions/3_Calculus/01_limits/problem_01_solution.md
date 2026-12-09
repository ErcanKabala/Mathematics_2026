# Exercise 1. Dominant Terms in a Sequence

## Question
We need to compute the limit of the sequence:
$$\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}$$
and explain why the highest-degree terms determine the result.

## Solution

### 1. Computing the Limit
To evaluate the $\frac{\infty}{\infty}$ indeterminate form, we factor out (or divide both numerator and denominator by) the highest power of $n$ appearing in the expression, which is $n^2$:
$$\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \lim_{n \to \infty} \frac{n^2\left(4 - \dfrac{3}{n} + \dfrac{1}{n^2}\right)}{n^2\left(2 + \dfrac{5}{n} - \dfrac{7}{n^2}\right)} = \lim_{n \to \infty} \frac{4 - \dfrac{3}{n} + \dfrac{1}{n^2}}{2 + \dfrac{5}{n} - \dfrac{7}{n^2}}$$

Since $\lim_{n \to \infty} \frac{1}{n} = 0$ and $\lim_{n \to \infty} \frac{1}{n^2} = 0$, applying the quotient and sum rules for limits yields:
$$\frac{4 - 3(0) + 0}{2 + 5(0) - 7(0)} = \frac{4}{2} = 2$$

### 2. Why the Highest-Degree Terms Determine the Result
As $n$ grows very large ($n \to \infty$), $n^2$ grows much faster than $n$ and the constant $1$. Consequently, the lower-degree terms $-3n + 1$ and $5n - 7$ become negligible relative to the leading quadratic terms $4n^2$ and $2n^2$ (their ratios to $n^2$, namely $-\frac{3}{n} + \frac{1}{n^2}$ and $\frac{5}{n} - \frac{7}{n^2}$, shrink to $0$). Thus, for large $n$, the fraction behaves asymptotically like $\frac{4n^2}{2n^2} = 2$.

### Verification
We verify the limit numerically by evaluating the sequence at $n = 100$ and $n = 1000$:
* At $n = 100$: $\frac{4(10000) - 3(100) + 1}{2(10000) + 5(100) - 7} = \frac{39701}{20493} \approx 1.9373$.
* At $n = 1000$: $\frac{4(10^6) - 3000 + 1}{2(10^6) + 5000 - 7} = \frac{3997001}{2004993} \approx 1.9935$, approaching $2$.