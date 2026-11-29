# Exercise 9. Ellipsoid and Its Cross-Sections

## Question
Consider the ellipsoid in $\mathbb{R}^3$ given by:
$$\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1$$
We need to state its semiaxis lengths, describe the horizontal cross-section at $z = 0$, and explain how the horizontal cross-sections $z = c$ change for $|c| < 4$.

## Solution

### 1. Semiaxis Lengths
Comparing $\frac{x^2}{3^2} + \frac{y^2}{2^2} + \frac{z^2}{4^2} = 1$ with the canonical ellipsoid equation $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_{\text{axis}}^2} = 1$:
* **Semiaxis along the $x$-axis:** $a = \sqrt{9} = 3$
* **Semiaxis along the $y$-axis:** $b = \sqrt{4} = 2$
* **Semiaxis along the $z$-axis:** $c_{\text{axis}} = \sqrt{16} = 4$

### 2. Cross-Section at $z = 0$
Setting $z = 0$ in the ellipsoid equation gives:
$$\frac{x^2}{9} + \frac{y^2}{4} = 1 \quad (\text{in the plane } z = 0)$$
This cross-section is an **ellipse** in the $xy$-plane centered at the origin $(0, 0, 0)$ with horizontal semiaxis $3$ along the $x$-axis and vertical semiaxis $2$ along the $y$-axis.

### 3. How Cross-Sections $z = c$ Change for $|c| < 4$
Intersecting the ellipsoid with a horizontal plane $z = c$ (where $|c| < 4$, so $1 - \frac{c^2}{16} > 0$) yields:
$$\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}$$
Dividing both sides by $1 - \frac{c^2}{16}$ puts the slice into canonical ellipse form:
$$\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1$$

* **Shape and Scaling:** For every $|c| < 4$, the cross-section is an **ellipse** centered at $(0, 0, c)$ with semiaxes:
  $$a(c) = 3\sqrt{1 - \frac{c^2}{16}}, \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}$$
  Because both semiaxes scale by the same factor $\sqrt{1 - \frac{c^2}{16}}$, all elliptical slices remain geometrically similar (preserving the $3:2$ aspect ratio).
* **Behavior as $c$ Varies:** The ellipse is largest at the equator $c = 0$ ($a(0) = 3, b(0) = 2$), shrinks symmetrically as $|c|$ increases toward $4$, degenerates into single polar points $(0, 0, 4)$ and $(0, 0, -4)$ when $c = \pm 4$, and vanishes (empty intersection) for $|c| > 4$.

### Verification
Testing a specific intermediate height $c = 2\sqrt{3}$ (so $c^2 = 12 < 16$) gives $1 - \frac{12}{16} = \frac{1}{4}$, so $\frac{x^2}{9/4} + \frac{y^2}{1} = 1$ — an ellipse with semiaxes $a(2\sqrt{3}) = \frac{3}{2}$ and $b(2\sqrt{3}) = 1$, confirming the scaling formulas.