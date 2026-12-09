# Exercise 11. An n-th Root

## Question
We need to compute:
$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}$$
and explain which term dominates and why the algebraic transformation looks different from the case of a quotient of polynomials.

## Solution

### 1. Computing the Limit
We factor out the faster-growing exponential term $5^n$ from inside the $n$-th root:
$$\sqrt[n]{5^n + 2^n} = \sqrt[n]{5^n \left(1 + \frac{2^n}{5^n}\right)} = \sqrt[n]{5^n} \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 5\left(1 + \left(\frac{2}{5}\right)^n\right)^{1/n}$$

Since $0 < \frac{2}{5} < 1$, we have $\lim_{n \to \infty} \left(\frac{2}{5}\right)^n = 0$. Furthermore, for all $n \ge 1$:
$$1 < 1 + \left(\frac{2}{5}\right)^n < 2 \implies 1 < \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < 2^{1/n}$$
Since $\lim_{n \to \infty} 2^{1/n} = 1$, the Squeeze Theorem implies $\lim_{n \to \infty} \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} = 1$. Multiplying by $5$ gives:
$$\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5 \cdot 1 = 5$$

### 2. Dominant Term and Comparison with Quotients of Polynomials
* **Which term dominates:** The exponential term **$5^n$** dominates $2^n$ because $5 > 2 > 0$, making the ratio $\left(\frac{2}{5}\right)^n$ decay exponentially to $0$.
* **Why the transformation looks different from polynomial quotients:** In a quotient of polynomials $\frac{P(n)}{Q(n)}$, we divide numerator and denominator by the highest power $n^k$ so that $n^k$ cancels out between top and bottom. Here, there is no denominator to cancel against; instead, we **factor out the dominant base raised to the $n$-th power ($5^n$)** inside the radical so that the $n$-th root $\sqrt[n]{5^n} = 5$ extracts the constant base outside the root, compressing the remaining factor $\left(1 + (2/5)^n\right)^{1/n}$ to $1$.

### Verification
Using the Squeeze Theorem directly on the original expression: since $5^n < 5^n + 2^n < 5^n + 5^n = 2 \cdot 5^n$, taking $n$-th roots gives:
$$5 < \sqrt[n]{5^n + 2^n} < 5 \cdot \sqrt[n]{2}$$
As $n \to \infty$, $5 \cdot \sqrt[n]{2} \to 5 \cdot 1 = 5$, confirming that the limit is $5$.