# Exercise 13. Fundamental Trigonometric Limit

## Question
Using the fundamental trigonometric limit:
$$\lim_{x \to 0} \frac{\sin x}{x} = 1$$
we need to compute:
$$\lim_{x \to 0} \frac{\sin 5x}{x} \qquad \text{and} \qquad \lim_{x \to 0} \frac{\sin 2x}{\sin 3x}$$
showing in each case how the expression is reduced to the fundamental limit.

## Solution

### 1. Computing $\lim_{x \to 0} \dfrac{\sin 5x}{x}$
To match the argument $5x$ inside the sine function with the denominator, we multiply and divide by $5$:
$$\lim_{x \to 0} \frac{\sin 5x}{x} = \lim_{x \to 0} 5 \cdot \frac{\sin 5x}{5x} = 5 \lim_{x \to 0} \frac{\sin 5x}{5x}$$

Substituting $u = 5x$, note that $u \to 0$ as $x \to 0$ (and $u \neq 0$ for $x \neq 0$), which reduces the limit directly to the fundamental pattern:
$$5 \lim_{u \to 0} \frac{\sin u}{u} = 5 \cdot 1 = 5$$

### 2. Computing $\lim_{x \to 0} \dfrac{\sin 2x}{\sin 3x}$
We divide both numerator and denominator by $x$ (for $x \neq 0$) and introduce the matching constants $2$ and $3$ in the denominators of each sine term:
$$\lim_{x \to 0} \frac{\sin 2x}{\sin 3x} = \lim_{x \to 0} \frac{\dfrac{\sin 2x}{x}}{\dfrac{\sin 3x}{x}} = \lim_{x \to 0} \frac{2 \cdot \dfrac{\sin 2x}{2x}}{3 \cdot \dfrac{\sin 3x}{3x}}$$

Using the substitutions $u = 2x \to 0$ and $v = 3x \to 0$, both $\frac{\sin 2x}{2x} \to 1$ and $\frac{\sin 3x}{3x} \to 1$. Applying the quotient rule for limits gives:
$$\frac{2 \cdot \lim_{u \to 0} \dfrac{\sin u}{u}}{3 \cdot \lim_{v \to 0} \dfrac{\sin v}{v}} = \frac{2 \cdot 1}{3 \cdot 1} = \frac{2}{3}$$

### Verification
Using the small-angle linear approximation $\sin \theta \approx \theta$ (in radians) for $\theta \approx 0$:
* $\frac{\sin 5x}{x} \approx \frac{5x}{x} = 5$.
* $\frac{\sin 2x}{\sin 3x} \approx \frac{2x}{3x} = \frac{2}{3}$.
  Both match our exact analytical limits.