# Exercise 11. Two Similar Surfaces

## Question
We are asked to compare the two surfaces in $\mathbb{R}^3$:
$$S_1 : x^2 + y^2 - z^2 = 1 \qquad \text{and} \qquad S_2 : x^2 + y^2 - z^2 = -1$$
For several values of $z = c$, we must check whether the cross-section exists and find its radius, and based on this, describe qualitatively the difference between the two surfaces and make sketches.

## Solution

### 1. Cross-Sections of $S_1 : x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet)
Setting $z = c$ gives $x^2 + y^2 = 1 + c^2$. Because $1 + c^2 \ge 1 > 0$ for **every** $c \in \mathbb{R}$, a circular cross-section exists at every height with radius $r_1(c) = \sqrt{1 + c^2}$:
* $c = 0$: $x^2 + y^2 = 1 \implies$ exists, radius $r_1(0) = 1$ (minimum waist).
* $c = \pm 1$: $x^2 + y^2 = 2 \implies$ exists, radius $r_1(\pm 1) = \sqrt{2}$.
* $c = \pm 2$: $x^2 + y^2 = 5 \implies$ exists, radius $r_1(\pm 2) = \sqrt{5}$.

### 2. Cross-Sections of $S_2 : x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets)
Setting $z = c$ gives $x^2 + y^2 = c^2 - 1$, so existence depends on whether $\vert{}c\vert{} \ge 1$:
* $c = 0$: $x^2 + y^2 = -1 \implies$ **does not exist** (no real points).
* $c = \pm \frac{1}{2}$: $x^2 + y^2 = -\frac{3}{4} \implies$ **does not exist** (no real points).
* $c = \pm 1$: $x^2 + y^2 = 0 \implies$ exists as **single vertex points** $(0, 0, 1)$ and $(0, 0, -1)$ (radius $r_2(\pm 1) = 0$).
* $c = \pm 2$: $x^2 + y^2 = 3 \implies$ exists, circle of radius $r_2(\pm 2) = \sqrt{3}$.
* $c = \pm 3$: $x^2 + y^2 = 8 \implies$ exists, circle of radius $r_2(\pm 3) = \sqrt{8} = 2\sqrt{2}$.

### 3. Qualitative Difference and Sketches
* **Qualitative Difference:** $S_1$ is a **single connected surface** (hyperboloid of one sheet) shaped like a continuous hourglass/cooling tower that never breaks, narrowing to a circular neck of radius $1$ at $z = 0$ and widening infinitely upward and downward. By contrast, $S_2$ splits into **two completely disconnected bowl-shaped sheets** (hyperboloid of two sheets) separated by an empty gap $-1 < z < 1$: one sheet opens upward from its vertex $(0, 0, 1)$ for $z \ge 1$, and the other opens downward from its vertex $(0, 0, -1)$ for $z \le -1$.
* **Sketches:**
```text
   S1: x^2 + y^2 - z^2 = 1          S2: x^2 + y^2 - z^2 = -1
       (One Sheet)                      (Two Sheets)

      \     z     /                     \     z     /
       \    ^    /                       \    ^    /
        )   |   (                         '---*---'  <-- vertex (0,0,1)
  -----(-+--O--+-)-----> y          ----------O----------> y (empty gap)
        )   |   (                         .---*---.  <-- vertex (0,0,-1)
       /    |    \                       /    |    \
      /     |     \                     /     |     \
```

### Verification
Setting $y = 0$ confirms the vertical profile in the $xz$-plane: $S_1$ gives $x^2 - z^2 = 1$ (a hyperbola crossing the $x$-axis at $(\pm 1, 0, 0)$), whereas $S_2$ gives $z^2 - x^2 = 1$ (a hyperbola crossing the $z$-axis at $(0, 0, \pm 1)$), matching both sketches.