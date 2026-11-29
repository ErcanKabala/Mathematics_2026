# Exercise 8. Sphere

## Question
We need to reduce the equation in $\mathbb{R}^3$:
$$x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0$$
to canonical form, find the center and radius of the sphere, and give two points on the sphere and check them in the equation.

## Solution

### 1. Completing the Square to Obtain Canonical Form
Grouping the $x$-, $y$-, and $z$-terms and moving $-2$ to the right-hand side:
$$(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2$$

Completing the square in each variable (adding $4$, $1$, and $9$ to both sides):
$$(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9$$
$$(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16$$

### 2. Center and Radius
Comparing $(x - 2)^2 + (y - (-1))^2 + (z - 3)^2 = 4^2$ with the canonical sphere equation $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:
* **Center:** $C = (2, -1, 3)$
* **Radius:** $R = \sqrt{16} = 4$

### 3. Two Points on the Sphere
Stepping $R = 4$ units from the center $(2, -1, 3)$ along the $x$-axis and $y$-axis gives two simple points on the sphere:
* **Point 1:** $P_1 = (2 + 4, -1, 3) = (6, -1, 3)$
* **Point 2:** $P_2 = (2, -1 + 4, 3) = (2, 3, 3)$

### Verification
We check both points in both the canonical equation and the original equation:
* **For $P_1 = (6, -1, 3)$:**
  * Canonical form: $(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0 + 0 = 16$ (True).
  * Original form: $6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0$ (True).
* **For $P_2 = (2, 3, 3)$:**
  * Canonical form: $(2 - 2)^2 + (3 + 1)^2 + (3 - 3)^2 = 0 + 4^2 + 0 = 16$ (True).
  * Original form: $2^2 + 3^2 + 3^2 - 4(2) + 2(3) - 6(3) - 2 = 4 + 9 + 9 - 8 + 6 - 18 - 2 = 28 - 28 = 0$ (True).