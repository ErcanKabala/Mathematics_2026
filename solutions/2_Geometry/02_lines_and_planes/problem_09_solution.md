# Exercise 9. Distances

## Question
We need to compute:
1. The perpendicular distance from the point $P = (2, 3)$ to the line $3x + 4y - 10 = 0$ in $\mathbb{R}^2$.
2. The perpendicular distance from the point $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$ in $\mathbb{R}^3$.

Then, we must compare the two formulas and explain their common geometric connection with the normal direction.

## Solution

### 1. Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$
The perpendicular distance from a point $(x_0, y_0)$ to a line $ax + by + c = 0$ is given by:
$$d(P, L) = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}$$
Substituting $a = 3, b = 4, c = -10$ and $(x_0, y_0) = (2, 3)$:
$$d(P, L) = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}} = \frac{|6 + 12 - 10|}{\sqrt{9 + 16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5} \quad (\text{or } 1.6)$$

### 2. Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$
The perpendicular distance from a point $(x_0, y_0, z_0)$ to a plane $ax + by + cz + d = 0$ is given by:
$$d(Q, \Pi) = \frac{|ax_0 + by_0 + cz_0 + d|}{\sqrt{a^2 + b^2 + c^2}}$$
Substituting $a = 2, b = -2, c = 1, d = -4$ and $(x_0, y_0, z_0) = (2, -1, 3)$:
$$d(Q, \Pi) = \frac{|2(2) - 2(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|4 + 2 + 3 - 4|}{\sqrt{4 + 4 + 1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}$$

### 3. Comparison and Connection with the Normal Direction
* **Comparison:** Both formulas are dimension-specific versions of the exact same general formula:
  $$\text{Distance} = \frac{|n \cdot X_0 + \text{const}|}{\|n\|} = \frac{|n \cdot (X_0 - X_1)|}{\|n\|}$$
  where $n$ is the normal vector ($n = (3, 4)$ in $\mathbb{R}^2$ and $n = (2, -2, 1)$ in $\mathbb{R}^3$), $X_0$ is the external point, and $X_1$ is any reference point lying on the line or plane (so $n \cdot X_1 + \text{const} = 0$).
* **Common Connection with the Normal Direction:** The shortest distance from an external point $X_0$ to a flat object (a line in $\mathbb{R}^2$ or a plane in $\mathbb{R}^3$) is measured strictly along the **normal direction** perpendicular to that object. Dividing $n$ by its magnitude $\|n\|$ produces the unit normal vector $\hat{n} = \frac{n}{\|n\|}$, and taking $|\hat{n} \cdot (X_0 - X_1)|$ measures the exact length of the orthogonal projection of the displacement vector $\vec{X_1 X_0}$ onto the normal direction.

### Verification
We can verify both distances by stepping backward along the unit normal vector $\hat{n}$ by the computed distance to land directly on the line and plane:
* **Part 1:** Stepping from $P = (2, 3)$ by $-\frac{8}{5}\hat{n} = -\frac{8}{25}(3, 4)$ gives $P' = \left(\frac{26}{25}, \frac{43}{25}\right)$, which satisfies $3\left(\frac{26}{25}\right) + 4\left(\frac{43}{25}\right) - 10 = \frac{250}{25} - 10 = 0$.
* **Part 2:** Stepping from $Q = (2, -1, 3)$ by $-\frac{5}{3}\hat{n} = -\frac{5}{9}(2, -2, 1)$ gives $Q' = \left(\frac{8}{9}, \frac{1}{9}, \frac{22}{9}\right)$, which satisfies $2\left(\frac{8}{9}\right) - 2\left(\frac{1}{9}\right) + \frac{22}{9} - 4 = \frac{36}{9} - 4 = 0$.