# Exercise 6. Shifted Ellipse

## Question
We are asked to reduce the general second-degree equation:
$$4x^2 + 9y^2 - 16x + 18y - 11 = 0$$
to canonical form, state the center and semiaxis lengths of the ellipse, and check that substituting the coordinates of the center into the left-hand side gives a value consistent with the canonical form obtained.

## Solution

### 1. Completing the Square to Reduce to Canonical Form
We group the $x$-terms and $y$-terms, factor out their leading coefficients, and move $-11$ to the right-hand side:
$$4(x^2 - 4x) + 9(y^2 + 2y) = 11$$

Completing each square inside the parentheses (adding $4$ inside the $x$-group, which adds $4 \cdot 4 = 16$ to the equation, and adding $1$ inside the $y$-group, which adds $9 \cdot 1 = 9$):
$$4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9$$
$$4(x - 2)^2 + 9(y + 1)^2 = 36$$

Dividing both sides by $36$ gives the canonical form:
$$\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$$

### 2. Center and Semiaxis Lengths
Comparing $\frac{(x - 2)^2}{3^2} + \frac{(y - (-1))^2}{2^2} = 1$ with $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:
* **Center:** $C = (2, -1)$
* **Horizontal semiaxis length (parallel to $x$-axis):** $a = \sqrt{9} = 3$
* **Vertical semiaxis length (parallel to $y$-axis):** $b = \sqrt{4} = 2$

### 3. Substituting the Center into the Left-Hand Side
Evaluating the original left-hand side $L(x, y) = 4x^2 + 9y^2 - 16x + 18y - 11$ at the center $(2, -1)$:
$$L(2, -1) = 4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = -36$$

**Consistency explanation:** Rewriting our completed-square identity gives:
$$4x^2 + 9y^2 - 16x + 18y - 11 = 4(x - 2)^2 + 9(y + 1)^2 - 36$$
At the center $(x, y) = (2, -1)$, both squared terms $(x - 2)^2$ and $(y + 1)^2$ vanish, leaving $-36$—which matches the right-hand side constant $36$ in $4(x - 2)^2 + 9(y + 1)^2 = 36$ (so dividing by $36$ makes the right-hand side equal to $1$).

### Verification
We verify two vertices of the shifted ellipse, $(2 + 3, -1) = (5, -1)$ and $(2, -1 + 2) = (2, 1)$, in both forms:
* At $(5, -1)$: $\frac{(5-2)^2}{9} + \frac{(-1+1)^2}{4} = 1$, and $4(25) + 9(1) - 16(5) + 18(-1) - 11 = 109 - 109 = 0$.
* At $(2, 1)$: $\frac{(2-2)^2}{9} + \frac{(1+1)^2}{4} = 1$, and $4(4) + 9(1) - 16(2) + 18(1) - 11 = 43 - 43 = 0$.