# Exercise 8. A Square Root in a Function Limit

## Question
We need to compute:
$$\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$$
by rationalizing the numerator, and compare this idea with Exercise 3 involving a sequence.

## Solution

### 1. Rationalizing the Numerator to Compute the Limit
Direct substitution of $x = 4$ gives the indeterminate form $\frac{\sqrt{4} - 2}{4 - 4} = \frac{0}{0}$. Multiplying both the numerator and denominator by the conjugate $\sqrt{x} + 2$ (which is positive for all $x \ge 0$) gives:
$$\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \lim_{x \to 4} \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{(\sqrt{x})^2 - 2^2}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}$$

Since $x \neq 4$ in the limit, we cancel the common factor $(x - 4)$:
$$= \lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4} \quad (\text{or } 0.25)$$

### 2. Comparison with Exercise 3
Both exercises rely on the **exact same algebraic mechanism**: multiplying by the conjugate expression $(A - B)(A + B) = A^2 - B^2$ to eliminate a square root from a difference that creates an indeterminate form:
* In **Exercise 3**, the subtraction $\sqrt{n^2 + 5n} - n$ produced an $\infty - \infty$ form as $n \to \infty$; conjugation canceled the dominant $n^2$ term and converted the difference into a sum in the denominator.
* In **Exercise 8**, the subtraction $\sqrt{x} - 2$ produced a $\frac{0}{0}$ form as $x \to 4$; conjugation eliminated the radical in the numerator to expose and cancel the hidden common zero factor $(x - 4)$.

### Verification
Alternatively, recognizing $x - 4 = (\sqrt{x} - 2)(\sqrt{x} + 2)$ as a difference of squares directly gives $\frac{\sqrt{x} - 2}{(\sqrt{x} - 2)(\sqrt{x} + 2)} = \frac{1}{\sqrt{x} + 2} \to \frac{1}{4}$ as $x \to 4$, confirming the result.