# Exercise 12. Recognizing a Surface from Cross-Sections

## Question
A surface in $\mathbb{R}^3$ has the following three geometric properties:
* The horizontal cross-section $z = 0$ is a single point.
* For $z > 0$, the horizontal cross-sections $z = \text{const}$ are circles with increasing radius.
* Vertical cross-sections containing the $Oz$ axis are parabolas.

We need to propose a simple equation for such a surface and justify our choice.

## Solution

### 1. Proposed Equation
A simple equation describing a surface with all three properties is the **circular paraboloid**:
$$z = x^2 + y^2$$

### 2. Justification of Each Property
1. **Cross-section $z = 0$ is a point:**
   Substituting $z = 0$ into $z = x^2 + y^2$ yields:
   $$x^2 + y^2 = 0$$
   Since $x^2 \ge 0$ and $y^2 \ge 0$ for real $x, y$, the only solution is $x = 0$ and $y = 0$, which is the single point $(0, 0, 0)$.
2. **For $z > 0$, cross-sections $z = \text{const}$ are circles with increasing radius:**
   Setting $z = c$ for any constant $c > 0$ gives:
   $$x^2 + y^2 = c$$
   This is the equation of a circle in the plane $z = c$ centered on the $z$-axis at $(0, 0, c)$ with radius $r(c) = \sqrt{c}$. Because $\sqrt{c}$ is a strictly increasing function of $c$ on $(0, \infty)$, the circles grow larger as $z$ increases (and for $z < 0$, $x^2 + y^2 = c < 0$ has no real points).
3. **Vertical cross-sections through the $Oz$ axis are parabolas:**
   Any vertical plane containing the $z$-axis can be parameterized using a radial coordinate $r \in \mathbb{R}$ at a fixed azimuth angle $\theta$ as $x = r\cos\theta$, $y = r\sin\theta$. Substituting into $z = x^2 + y^2$ gives:
   $$z = (r\cos\theta)^2 + (r\sin\theta)^2 = r^2(\cos^2\theta + \sin^2\theta) = r^2$$
   In particular, intersecting with the $yz$-plane ($x = 0$) gives $z = y^2$, and intersecting with the $xz$-plane ($y = 0$) gives $z = x^2$ — both upward-opening parabolas with vertex at the origin.

### Verification
We check specific values of $z$: at $z = 1$, $x^2 + y^2 = 1$ (circle of radius $1$); at $z = 4$, $x^2 + y^2 = 4$ (circle of radius $2 > 1$); and along the vertical plane $y = x$, $z = 2x^2$, which is an upward-opening parabola through $(0, 0, 0)$ and $(1, 1, 2)$. All three required conditions hold.