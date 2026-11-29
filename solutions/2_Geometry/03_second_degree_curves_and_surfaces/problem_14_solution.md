# Exercise 14. Cone and Cylinder

## Question
We need to compare the two surfaces in $\mathbb{R}^3$:
$$S_1 : x^2 + y^2 = z^2 \qquad \text{and} \qquad S_2 : x^2 + y^2 = 4$$
For each surface, we must describe the cross-sections $z = c$, $x = 0$, and $y = 0$, make a sketch, and explain why the radius of the horizontal cross-section depends on $z$ in the first case but is constant in the second.

## Solution

### 1. First Surface: $x^2 + y^2 = z^2$ (Circular Cone)
* **Cross-sections $z = c$:** $x^2 + y^2 = c^2$:
  * For $c \neq 0$: a **circle** centered at $(0, 0, c)$ with radius $r(c) = \vert{}c\vert{}$.
  * For $c = 0$: a **single point** $(0, 0, 0)$ (the apex/vertex of the cone).
* **Cross-section $x = 0$ ($yz$-plane):** $y^2 = z^2 \implies z = \pm y$ — a pair of **intersecting lines** passing through the origin at $45^\circ$.
* **Cross-section $y = 0$ ($xz$-plane):** $x^2 = z^2 \implies z = \pm x$ — a pair of **intersecting lines** passing through the origin at $45^\circ$.
* **Sketch:**
```text
        . - z - .
       (____^____)  <-- circle of radius |c|
        \   |   /
         \  |  /
          \ | /
     ------ O ------> y   <-- vertex at (0,0,0)
          / | \
         /  |  \
       (____|____)
```

### 2. Second Surface: $x^2 + y^2 = 4$ (Right Circular Cylinder)
* **Cross-sections $z = c$:** $x^2 + y^2 = 4$ — a **circle** centered at $(0, 0, c)$ with **constant radius $r = 2$** for every $c \in \mathbb{R}$.
* **Cross-section $x = 0$ ($yz$-plane):** $y^2 = 4 \implies y = \pm 2$ — a pair of **parallel vertical lines** at $y = 2$ and $y = -2$.
* **Cross-section $y = 0$ ($xz$-plane):** $x^2 = 4 \implies x = \pm 2$ — a pair of **parallel vertical lines** at $x = 2$ and $x = -2$.
* **Sketch:**
```text
        . - z - .
       (____^____)  <-- circle of constant radius 2
       |    |    |
       |    |    |  <-- parallel vertical generators
     --|----O----|-- > y
       |    |    |
       (____|____)
```

### 3. Why the Radius Depends on $z$ for the Cone but Is Constant for the Cylinder
* In $x^2 + y^2 = z^2$, the variable $z$ **appears explicitly** in the equation. At height $z = c$, the horizontal distance from the $z$-axis is $\sqrt{x^2 + y^2} = \sqrt{c^2} = |c|$, so the radius scales linearly with $|z|$ as the surface expands away from the apex.
* In $x^2 + y^2 = 4$, the variable $z$ **is completely absent** from the equation (meaning $z$ is unconstrained). Every point $(x, y)$ on the circle $x^2 + y^2 = 4$ in the $xy$-plane generates an entire vertical line parallel to the $z$-axis, keeping the radius fixed at $\sqrt{4} = 2$ at every height.

### Verification
Checking height $z = 2$ and height $z = 5$: on the cone, $(2, 0, 2)$ and $(5, 0, 5)$ lie on the surface (radii $2$ and $5$), whereas on the cylinder, $(2, 0, 2)$ and $(2, 0, 5)$ lie on the surface (constant radius $2$).