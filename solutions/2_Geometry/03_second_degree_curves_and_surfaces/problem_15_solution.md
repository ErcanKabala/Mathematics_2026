# Exercise 15. Recognition and Sketch Without a Given Name

## Question
Consider the two equations:
1. $4x^2 + 9y^2 - 8x + 36y + 4 = 0$
2. $4x^2 + y^2 = z^2$

* For the **first equation**, we must reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.
* For the **second equation**, without starting from a ready-made name, we must first describe the horizontal cross-sections $z = c$ and the vertical cross-sections by the planes $x = 0$ and $y = 0$ (paying attention to the different scales along the axes), and only then identify the surface and make a sketch.

## Solution

### Part 1: First Equation ($4x^2 + 9y^2 - 8x + 36y + 4 = 0$)

* **Reduction to Canonical Form:**
Grouping $x$- and $y$-terms and completing the square:
$$4(x^2 - 2x) + 9(y^2 + 4y) = -4$$
$$4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4 + 36 = 36$$
$$4(x - 1)^2 + 9(y + 2)^2 = 36 \xrightarrow{\div 36} \frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1$$

* **Recognition and Important Features:**
  * **Curve Type:** **Shifted ellipse** (oriented horizontally).
  * **Center:** $C = (1, -2)$.
  * **Semiaxes:** Horizontal semi-major axis $a = \sqrt{9} = 3$, vertical semi-minor axis $b = \sqrt{4} = 2$.
  * **Vertices & Co-vertices:** Vertices at $(1 \pm 3, -2) = (-2, -2)$ and $(4, -2)$; co-vertices at $(1, -2 \pm 2) = (1, -4)$ and $(1, 0)$ (tangent to the $x$-axis at $(1, 0)$).
  * **Foci:** Focal distance $c = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5}$, so foci are at $(1 \pm \sqrt{5}, -2)$.

* **Sketch:**
```text
           y
           ^
  ---------O--(1,0)----------> x
         / |    |    \
  (-2,-2)--+---C(1,-2)+--(4,-2)
         \ |    |    /
           +--(1,-4)-+
```

---

### Part 2: Second Equation ($4x^2 + y^2 = z^2$)

* **Horizontal Cross-Sections ($z = c$):**
Setting $z = c$ gives $4x^2 + y^2 = c^2$:
  * For $c = 0$: $4x^2 + y^2 = 0 \implies$ a **single point** at the origin $(0, 0, 0)$.
  * For $c \neq 0$: dividing by $c^2$ yields:
$$\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1$$
Each horizontal slice at height $z = c \neq 0$ is an **ellipse** centered at $(0, 0, c)$ whose semiaxes grow linearly with $\vert{}c\vert{}$: the semiaxis along $x$ is $a(c) = \frac{\vert{}c\vert{}}{2}$, while the semiaxis along $y$ is $b(c) = \vert{}c\vert{}$. Thus, every horizontal slice is stretched twice as wide in the $y$-direction as in the $x$-direction ($b(c) = 2a(c)$).

* **Vertical Cross-Sections by Coordinate Planes:**
  * **Plane $x = 0$ ($yz$-plane):** $y^2 = z^2 \implies z = \pm y$. This is a pair of **intersecting lines** through the origin with slopes $\pm 1$ ($45^\circ$ angles with the $y$- and $z$-axes).
  * **Plane $y = 0$ ($xz$-plane):** $4x^2 = z^2 \implies z = \pm 2x$. This is a pair of **steeper intersecting lines** through the origin with slopes $\pm 2$ (rising twice as fast in $z$ per unit of $x$, reflecting the narrower $x$-scale).

* **Identification and Sketch:**
Because horizontal cross-sections are concentric ellipses whose dimensions scale linearly with $\vert{}z\vert{}$ from a single apex at $(0, 0, 0)$, and vertical cross-sections through the $z$-axis are pairs of intersecting straight lines, this surface is an **elliptic cone** (double elliptic cone) aligned along the $z$-axis:
```text
          . - z - .
         (____^____)   <-- elliptical slice (semiaxis |c|/2 along x, |c| along y)
          \   |   /
           \  |  /     <-- straight-line generators (z = +-y in x=0, z = +-2x in y=0)
            \ | /
       ------ O ------> y
            / | \
           /  |  \
         (____|____)
```

### Verification
* **First equation at $(1, 0)$:** $\frac{(1-1)^2}{9} + \frac{(0+2)^2}{4} = 1$, and $4(1)^2 + 9(0)^2 - 8(1) + 36(0) + 4 = 4 - 8 + 4 = 0$ (True).
* **Second equation at $z = 2$:** $4x^2 + y^2 = 4 \implies \frac{x^2}{1^2} + \frac{y^2}{2^2} = 1$, confirming an ellipse with $x$-semiaxis $1 = \frac{2}{2}$ and $y$-semiaxis $2$.