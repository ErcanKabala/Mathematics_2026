# Exercise 3. Ellipse

## Question
For the ellipse given by:
$$\frac{x^2}{25} + \frac{y^2}{9} = 1$$
we need to find the semiaxis lengths, find the intercepts with the coordinate axes, make a sketch, and explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

### 1. Semiaxis Lengths
Comparing $\frac{x^2}{25} + \frac{y^2}{9} = 1$ with the canonical ellipse equation $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$:
* **Horizontal semiaxis length (along the $x$-axis):** $a = \sqrt{25} = 5$
* **Vertical semiaxis length (along the $y$-axis):** $b = \sqrt{9} = 3$

### 2. Intercepts with the Coordinate Axes
* **$x$-axis intercepts (setting $y = 0$):**
  $$\frac{x^2}{25} = 1 \implies x^2 = 25 \implies x = \pm 5 \implies (-5, 0) \text{ and } (5, 0)$$
* **$y$-axis intercepts (setting $x = 0$):**
  $$\frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3 \implies (0, -3) \text{ and } (0, 3)$$

### 3. Sketch and Stretching Explanation
* **Sketch:**
```text
            y
            ^
          3 +------(0,3)------+
        /   |                 |   \
  (-5,0)----+--------O--------+----(5,0)---> x
        \   |        0        |   /
         -3 +-----(0,-3)------+
```
* **Stretching Explanation:** The ellipse is **more stretched along the horizontal $x$-axis** because its horizontal semiaxis ($a = 5$) is longer than its vertical semiaxis ($b = 3$). Directly in the equation, this is visible from the denominators under $x^2$ and $y^2$: the denominator under $x^2$ is $25$, which is larger than the denominator $9$ under $y^2$, allowing $x$ to reach larger magnitudes ($\pm 5$) than $y$ ($\pm 3$) before the sum reaches $1$.

### Verification
We verify all four axis intercepts in the equation $\frac{x^2}{25} + \frac{y^2}{9} = 1$:
* At $(\pm 5, 0)$: $\frac{(\pm 5)^2}{25} + \frac{0^2}{9} = \frac{25}{25} + 0 = 1$ (True).
* At $(0, \pm 3)$: $\frac{0^2}{25} + \frac{(\pm 3)^2}{9} = 0 + \frac{9}{9} = 1$ (True).