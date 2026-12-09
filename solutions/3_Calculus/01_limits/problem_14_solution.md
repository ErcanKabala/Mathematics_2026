# Exercise 14. A $0/0$ Limit with Trigonometry

## Question
We need to compute:
$$\lim_{x \to 0} \frac{1 - \cos x}{x^2}$$
and justify the result without using l'Hôpital's rule, by combining a trigonometric identity and the fundamental trigonometric limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$.

## Solution

### 1. Applying a Trigonometric Identity
Direct substitution of $x = 0$ yields $\frac{1 - \cos 0}{0^2} = \frac{0}{0}$. Recall the double-angle (half-angle) cosine identity $\cos x = 1 - 2\sin^2\left(\frac{x}{2}\right)$, which rearranges to:
$$1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$$

Substituting this identity into the limit expression and rewriting $x^2 = 4\left(\frac{x}{2}\right)^2$ gives:
$$\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} = \frac{1}{2} \lim_{x \to 0} \left(\frac{\sin(x/2)}{x/2}\right)^2$$

### 2. Reducing to the Fundamental Trigonometric Limit
Let $u = \frac{x}{2}$. As $x \to 0$ (with $x \neq 0$), we have $u \to 0$ (with $u \neq 0$). Using the fundamental limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$ and the product rule for limits:
$$\frac{1}{2} \left(\lim_{u \to 0} \frac{\sin u}{u}\right)^2 = \frac{1}{2} \cdot 1^2 = \frac{1}{2} \quad (\text{or } 0.5)$$

### Verification
We verify the result using an independent trigonometric identity — multiplying numerator and denominator by the conjugate $1 + \cos x$ and using $1 - \cos^2 x = \sin^2 x$:
$$\lim_{x \to 0} \frac{1 - \cos x}{x^2} \cdot \frac{1 + \cos x}{1 + \cos x} = \lim_{x \to 0} \frac{\sin^2 x}{x^2(1 + \cos x)} = \left(\lim_{x \to 0} \frac{\sin x}{x}\right)^2 \cdot \lim_{x \to 0} \frac{1}{1 + \cos x} = 1^2 \cdot \frac{1}{1 + 1} = \frac{1}{2}$$
Both trigonometric methods give the exact same result $\frac{1}{2}$.