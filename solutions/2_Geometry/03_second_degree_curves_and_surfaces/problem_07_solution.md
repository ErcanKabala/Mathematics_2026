# Exercise 7. Classifying a Second-Degree Equation

## Question
We need to determine the type of geometric object in $\mathbb{R}^2$ described by each of the following four equations:
1. $4x^2 + 9y^2 = 36$
2. $x^2 - y^2 = 1$
3. $x^2 - 4y = 0$
4. $x^2 + y^2 + 1 = 0$

In the fourth case, we must also explain why there are no real points satisfying the equation.

## Solution

### 1. Equation 1: $4x^2 + 9y^2 = 36$
Dividing both sides by $36$ puts the equation into canonical form:
$$\frac{x^2}{9} + \frac{y^2}{4} = 1$$
* **Type of Object:** **Ellipse** centered at $(0, 0)$ with horizontal semiaxis $a = 3$ and vertical semiaxis $b = 2$.

### 2. Equation 2: $x^2 - y^2 = 1$
This is already in canonical form $\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1$:
* **Type of Object:** **Hyperbola** (specifically, an equilateral/rectangular hyperbola) centered at $(0, 0)$ with vertices at $(\pm 1, 0)$ and perpendicular asymptotes $y = \pm x$.

### 3. Equation 3: $x^2 - 4y = 0$
Rearranging to isolate the linear term gives $x^2 = 4y$, matching the canonical form $x^2 = 4py$ with $p = 1$:
* **Type of Object:** **Parabola** with vertex at $(0, 0)$, vertical axis of symmetry ($x = 0$), opening upward (focus at $(0, 1)$, directrix $y = -1$).

### 4. Equation 4: $x^2 + y^2 + 1 = 0$
Rewriting as $x^2 + y^2 = -1$:
* **Type of Object:** **Empty set ($\emptyset$)** (a degenerate "imaginary circle" containing **no real points**).
* **Explanation:** For every pair of real numbers $(x, y) \in \mathbb{R}^2$, squares of real numbers are always non-negative ($x^2 \ge 0$ and $y^2 \ge 0$). Adding $1$ therefore satisfies:
  $$x^2 + y^2 + 1 \ge 0 + 0 + 1 = 1 > 0$$
  Because the left-hand side is strictly greater than or equal to $1$ for all $(x, y) \in \mathbb{R}^2$, it can never equal $0$.

### Verification
We verify each classification with quick substitution checks:
* Equation 1 holds at $(3, 0)$ ($4(9) + 0 = 36$) and $(0, 2)$ ($0 + 9(4) = 36$), confirming distinct semiaxes $3 \neq 2$.
* Equation 2 holds at $(1, 0)$ and $(-1, 0)$, while $x = 0$ gives $-y^2 = 1$ (no $y$-intercepts), confirming a hyperbola.
* Equation 3 holds at $(0, 0)$, $(2, 1)$, and $(-2, 1)$, confirming symmetry about $x = 0$ and upward opening.
* Equation 4 attains its global minimum value of $1$ at $(x, y) = (0, 0)$, confirming zero real solutions.