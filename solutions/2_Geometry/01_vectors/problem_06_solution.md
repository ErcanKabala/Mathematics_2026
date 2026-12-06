# Exercise 6. Projection and Perpendicular Component

## Question
We need to find the orthogonal projection of $u = (4, 2)$ onto the direction of $v = (1, 1)$ in $\mathbb{R}^2$. Then, we must compute the residual vector:
$$r = u - \operatorname{proj}_v u$$
verify that $r \cdot v = 0$, and explain this result geometrically.

## Solution

### 1. Computing the Orthogonal Projection $\operatorname{proj}_v u$
The orthogonal projection of $u$ onto $v$ is given by:
$$\operatorname{proj}_v u = \frac{u \cdot v}{v \cdot v} v$$

Computing the required dot products:
$$u \cdot v = (4)(1) + (2)(1) = 4 + 2 = 6$$
$$v \cdot v = \|v\|^2 = 1^2 + 1^2 = 2$$

Substituting these into the projection formula:
$$\operatorname{proj}_v u = \frac{6}{2}(1, 1) = 3(1, 1) = (3, 3)$$

### 2. Computing the Residual Vector $r$
Subtracting the projection from the original vector $u$:
$$r = u - \operatorname{proj}_v u = (4, 2) - (3, 3) = (4 - 3, \; 2 - 3) = (1, -1)$$

### 3. Geometric Explanation of $r \cdot v = 0$
Geometrically, $\operatorname{proj}_v u = (3, 3)$ represents the foot of the perpendicular dropped from the tip of $u = (4, 2)$ onto the line spanned by $v = (1, 1)$. The difference vector $r = u - \operatorname{proj}_v u = (1, -1)$ connects that closest point on the line directly to the tip of $u$. Because the shortest segment from a point to a line always meets the line at a $90^\circ$ angle, $r$ must be orthogonal to the line's direction $v$, which algebraically translates to $r \cdot v = 0$.

### Verification
We verify that $r \cdot v = 0$ and that $\operatorname{proj}_v u + r = u$:
* **Orthogonality check:** $r \cdot v = (1)(1) + (-1)(1) = 1 - 1 = 0$.
* **Reconstruction check:** $\operatorname{proj}_v u + r = (3, 3) + (1, -1) = (4, 2) = u$.