# Exercise 2. Different Growth Rates

## Question
We need to compute the two sequence limits:
$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} \qquad \text{and} \qquad \lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}$$
Then, we must compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### 1. Computing the First Limit
We divide both the numerator and denominator by $n^2$ (the highest power in the denominator):
$$\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = \lim_{n \to \infty} \frac{\dfrac{3}{n} + \dfrac{1}{n^2}}{1 + \dfrac{4}{n^2}} = \frac{0 + 0}{1 + 0} = 0$$

### 2. Computing the Second Limit
We divide both the numerator and denominator by $n^2$ (the highest power in the denominator) to isolate the excess growth factor $n$:
$$\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = \lim_{n \to \infty} \frac{2n - \dfrac{1}{n}}{5 + \dfrac{1}{n^2}} = \lim_{n \to \infty} n \cdot \frac{2 - \dfrac{1}{n^2}}{5 + \dfrac{1}{n^2}}$$
Since $n \to +\infty$ and $\frac{2 - 1/n^2}{5 + 1/n^2} \to \frac{2}{5} > 0$, their product grows without bound:
$$\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = +\infty$$

### 3. Comparison and General Observation on Polynomial Degrees
* **Comparison:** In the first sequence, the denominator grows quadratically ($n^2$) while the numerator grows only linearly ($n$), pulling the ratio down to $0$. In the second sequence, the numerator grows cubically ($n^3$) while the denominator grows only quadratically ($n^2$), leaving an uncompensated linear factor $\frac{2}{5}n$ that drives the sequence to $+\infty$.
* **General Rule for Rational Sequences $\lim_{n \to \infty} \dfrac{P(n)}{Q(n)}$:** Let $P(n) = a_p n^p + \dots + a_0$ ($a_p \neq 0$) and $Q(n) = b_q n^q + \dots + b_0$ ($b_q \neq 0$):
  1. If **$\deg P < \deg Q$** ($p < q$), the denominator dominates and $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = 0$.
  2. If **$\deg P = \deg Q$** ($p = q$), the growth rates balance and $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$.
  3. If **$\deg P > \deg Q$** ($p > q$), the numerator dominates and the sequence diverges to $+\infty$ (if $\frac{a_p}{b_q} > 0$) or $-\infty$ (if $\frac{a_p}{b_q} < 0$).

### Verification
Evaluating both sequences at $n = 100$:
* First sequence: $\frac{301}{10004} \approx 0.0301$ (approaching $0$).
* Second sequence: $\frac{2(10^6) - 100}{5(10^4) + 1} = \frac{1999900}{50001} \approx 39.997 \approx \frac{2}{5}(100)$ (growing without bound).