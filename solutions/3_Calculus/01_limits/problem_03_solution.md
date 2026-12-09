# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question
We need to compute:
$$\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right)$$
using the conjugate expression, and explain why this algebraic transformation removes the difficulty.

## Solution

### 1. Multiplying by the Conjugate Expression
Direct inspection leads to the indeterminate form $\infty - \infty$. To resolve it, we multiply and divide by the conjugate expression $\sqrt{n^2 + 5n} + n$ (which is strictly positive for all $n \ge 1$) and apply $(A - B)(A + B) = A^2 - B^2$:
$$\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n}$$
$$= \lim_{n \to \infty} \frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n} = \lim_{n \to \infty} \frac{5n}{\sqrt{n^2 + 5n} + n}$$

Now we factor $n = \sqrt{n^2}$ (valid since $n > 0$) out of the denominator and cancel $n$:
$$= \lim_{n \to \infty} \frac{5n}{n\left(\sqrt{1 + \dfrac{5}{n}} + 1\right)} = \lim_{n \to \infty} \frac{5}{\sqrt{1 + \dfrac{5}{n}} + 1}$$

Since $\lim_{n \to \infty} \frac{5}{n} = 0$, we obtain:
$$\frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2} \quad (\text{or } 2.5)$$

### 2. Why This Transformation Removes the Difficulty
In the original expression $\sqrt{n^2 + 5n} - n$, we are subtracting two terms that both tend to $+\infty$, so their leading $n$-scale behavior cancels out in a hidden way. Multiplying by the conjugate applies the difference-of-squares identity to eliminate the square root in the numerator, explicitly canceling $n^2 - n^2 = 0$ and leaving $5n$. Simultaneously, it moves the square root into the denominator as a **sum** ($\sqrt{n^2 + 5n} + n$), where two positive quantities add together ($\infty + \infty$) rather than cancel, turning the problem into a standard ratio of dominant terms.

### Verification
Completing the square inside the radical gives $\sqrt{n^2 + 5n} = \sqrt{\left(n + \frac{5}{2}\right)^2 - \frac{25}{4}} \approx n + \frac{5}{2}$ for large $n$, so $\sqrt{n^2 + 5n} - n \approx \left(n + \frac{5}{2}\right) - n = \frac{5}{2}$. At $n = 1000$, $\sqrt{1005000} - 1000 \approx 1002.4969 - 1000 = 2.4969$, confirming $\frac{5}{2}$.