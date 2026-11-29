# Exercise 2. Circle by Completing the Square

## Question
We are asked to reduce the general second-degree equation:
$$x^2 + y^2 - 6x + 4y - 3 = 0$$
to canonical form, find the center and radius of the circle, and substitute two simple points from the circle into both forms of the equation.

## Solution

### 1. Completing the Square to Obtain Canonical Form
We group the $x$-terms and $y$-terms together and move the constant term to the right-hand side:
$$(x^2 - 6x) + (y^2 + 4y) = 3$$

To complete each square, we add $\left(\frac{-6}{2}\right)^2 = 9$ for $x$ and $\left(\frac{4}{2}\right)^2 = 4$ for $y$ to both sides:
$$(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4$$
$$(x - 3)^2 + (y + 2)^2 = 16$$

### 2. Identifying the Center and Radius
Comparing $(x - 3)^2 + (y + 2)^2 = 4^2$ with the canonical circle equation $(x - h)^2 + (y - k)^2 = r^2$:
* **Center:** $C = (3, -2)$
* **Radius:** $r = \sqrt{16} = 4$

### 3. Finding Two Simple Points on the Circle
Moving $r = 4$ units horizontally or vertically from the center $(3, -2)$ gives integer-coordinate points on the circle:
* **Point 1:** $P_1 = (3 + 4, -2) = (7, -2)$
* **Point 2:** $P_2 = (3, -2 + 4) = (3, 2)$

### Verification
We substitute both points into the canonical equation $(x - 3)^2 + (y + 2)^2 = 16$ and the original general equation $x^2 + y^2 - 6x + 4y - 3 = 0$:
* **For $P_1 = (7, -2)$:**
  * Canonical form: $(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16$ (True).
  * General form: $7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 53 - 53 = 0$ (True).
* **For $P_2 = (3, 2)$:**
  * Canonical form: $(3 - 3)^2 + (2 + 2)^2 = 0^2 + 4^2 = 16$ (True).
  * General form: $3^2 + 2^2 - 6(3) + 4(2) - 3 = 9 + 4 - 18 + 8 - 3 = 21 - 21 = 0$ (True).