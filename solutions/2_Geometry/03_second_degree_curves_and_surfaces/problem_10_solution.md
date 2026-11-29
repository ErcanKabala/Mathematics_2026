# Exercise 10. Paraboloids

## Question
We need to compare the two surfaces in $\mathbb{R}^3$:
$$S_1 : z = x^2 + y^2 \qquad \text{and} \qquad S_2 : z = x^2 - y^2$$
For each surface, we must describe the cross-sections $x = 0$, $y = 0$, and $z = c$, and make a qualitative sketch.

## Solution

### 1. First Surface: $z = x^2 + y^2$ (Circular / Elliptic Paraboloid)
* **Cross-section $x = 0$ ($yz$-plane):** $z = y^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
* **Cross-section $y = 0$ ($xz$-plane):** $z = x^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
* **Cross-sections $z = c$ (horizontal planes):** $x^2 + y^2 = c$:
  * For $c > 0$: a **circle** centered at $(0, 0, c)$ with radius $r = \sqrt{c}$ (growing wider with $c$).
  * For $c = 0$: a **single point** $(0, 0, 0)$ (the vertex/minimum of the bowl).
  * For $c < 0$: **empty set** (no real points exist below $z = 0$).
* **Qualitative Sketch (Bowl Opening Upward):**
```text
             z
             ^
         . - | - .
       (_____|_____)   <-- circular level curves (z = c > 0)
        \    |    /
         \   |   /
          \  |  /      <-- upward parabolas in x=0 and y=0
           \ | /
            \|/
     --------O--------> y
```

### 2. Second Surface: $z = x^2 - y^2$ (Hyperbolic Paraboloid / Saddle Surface)
* **Cross-section $x = 0$ ($yz$-plane):** $z = -y^2$ — a **downward-opening parabola** with vertex at $(0, 0, 0)$.
* **Cross-section $y = 0$ ($xz$-plane):** $z = x^2$ — an **upward-opening parabola** with vertex at $(0, 0, 0)$.
* **Cross-sections $z = c$ (horizontal planes):** $x^2 - y^2 = c$:
  * For $c > 0$: a **hyperbola** opening in the $\pm x$-direction with vertices at $(\pm \sqrt{c}, 0, c)$.
  * For $c = 0$: $x^2 - y^2 = 0 \implies y = \pm x$, a pair of **intersecting straight lines** in the plane $z = 0$.
  * For $c < 0$: $y^2 - x^2 = \vert{}c\vert{}$, a **hyperbola** opening in the $\pm y$-direction with vertices at $(0, \pm \sqrt{\vert{}c\vert{}}, c)$.
* **Qualitative Sketch (Saddle Shape):**
```text
             z
        \    ^    /
         \   |   /   <-- upward parabola along x (y=0)
          \  |  /
           .-O-.     <-- saddle point at (0,0,0)
          /  |  \
         /   |   \   <-- downward parabola along y (x=0)
        /         \
```

### 3. Comparison
In $z = x^2 + y^2$, both principal vertical cross-sections ($x = 0$ and $y = 0$) curve **upward**, enclosing circular horizontal slices into a convex bowl. In $z = x^2 - y^2$, the two principal vertical cross-sections curve in **opposite directions** (upward along $x$, downward along $y$), creating a saddle point at the origin and hyperbolic horizontal slices.

### Verification
Testing the point $(1, 1, z)$ on both surfaces confirms their different geometries: on $S_1$, $z = 1^2 + 1^2 = 2 > 0$ (above the $xy$-plane), whereas on $S_2$, $z = 1^2 - 1^2 = 0$ (lying directly on the line $y = x$ in the plane $z = 0$).