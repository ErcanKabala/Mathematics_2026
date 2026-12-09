# Exercise 5. The Classical Limit Leading to the Number $e$

## Question
We need to compute the classical sequence limit:
$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n$$
calculate several values for increasing $n$, compare the observed behavior with the value of the limit, and explain why a few numerical values do not constitute a mathematical proof.

## Solution

### 1. Value of the Limit
By the standard definition of Euler's number $e$, this fundamental limit equals:
$$\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.7182818$$

### 2. Computing Values for Increasing $n$ and Comparing with $e$
Evaluating $x_n = \left(1 + \frac{1}{n}\right)^n$ for progressively larger powers of $10$:
* $n = 1$: $\left(1 + \frac{1}{1}\right)^1 = 2^1 = 2.00000$
* $n = 10$: $\left(1 + \frac{1}{10}\right)^{10} = (1.1)^{10} \approx 2.59374$
* $n = 100$: $\left(1 + \frac{1}{100}\right)^{100} = (1.01)^{100} \approx 2.70481$
* $n = 1000$: $\left(1 + \frac{1}{1000}\right)^{1000} = (1.001)^{1000} \approx 2.71692$
* $n = 10000$: $\left(1 + \frac{1}{10000}\right)^{10000} = (1.0001)^{10000} \approx 2.71815$

**Comparison:** As $n$ increases, the sequence values rise monotonically from below toward $e \approx 2.71828$, gaining roughly one additional decimal place of accuracy each time $n$ is multiplied by $10$.

### 3. Why a Few Values Do Not Constitute a Proof
A limit is a statement about the behavior of $x_n$ for **all** sufficiently large $n$ (for every tolerance $\varepsilon > 0$, there exists $N$ such that $|x_n - L| < \varepsilon$ for all $n > N$). Any finite table of computed numbers—no matter how large $n$ gets—only inspects a finite initial segment of the sequence. From finite data alone, one cannot rule out that the sequence might eventually level off at a slightly different value (such as $2.7183$), oscillate, or diverge for $n > 10^{100}$. A valid proof requires an analytical argument covering all $n \in \mathbb{N}$ simultaneously (for example, using the Binomial Theorem to prove that $x_n$ is strictly increasing and bounded above by $3$).

### Verification
Using the Binomial Theorem for $n = 3$, $x_3 = \left(1 + \frac{1}{3}\right)^3 = 1 + 3\left(\frac{1}{3}\right) + 3\left(\frac{1}{9}\right) + \frac{1}{27} = 2 + \frac{1}{3} + \frac{1}{27} = \frac{64}{27} \approx 2.37037$, which sits between $x_1 = 2$ and $x_{10} \approx 2.59374$, confirming the monotonic increase toward $e$.