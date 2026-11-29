# Exercise 4. Parabola

## Question
For the parabola given by:
$$y^2 = 12x$$
we need to identify the vertex, axis of symmetry, and opening direction, find the points on the parabola corresponding to $x = 3$, and use them to make a sketch.

## Solution

### 1. Vertex, Axis of Symmetry, and Opening Direction
Comparing $y^2 = 12x$ with the canonical horizontal parabola equation $y^2 = 4px$:
* **Vertex:** $V = (0, 0)$
* **Axis of symmetry:** The **$x$-axis** ($y = 0$), because replacing $y$ by $-y$ leaves $(-y)^2 = y^2 = 12x$ unchanged.
* **Opening direction:** Since $y^2 \ge 0$ for all real $y$, we must have $12x \ge 0 \implies x \ge 0$ (with $4p = 12 \implies p = 3 > 0$), so the parabola **opens to the right** (along the positive $x$-direction).

### 2. Points on the Parabola for $x = 3$
Substituting $x = 3$ into $y^2 = 12x$ gives:
$$y^2 = 12(3) = 36 \implies y = \pm 6$$
Thus, the two points on the parabola at $x = 3$ (the endpoints of the latus rectum) are:
$$P_1 = (3, 6) \quad \text{and} \quad P_2 = (3, -6)$$

### 3. Sketch
```text
          y
          ^          * (3,6)
          |        /
          |      /
          |    /
  --------+---O------F(3,0)--------> x
          |    \
          |      \
          |        \
          |          * (3,-6)
```

### Verification
We verify both points $(3, 6)$ and $(3, -6)$ in the original equation $y^2 = 12x$:
* For $(3, 6)$: $y^2 = 6^2 = 36$ and $12x = 12(3) = 36$ (True).
* For $(3, -6)$: $y^2 = (-6)^2 = 36$ and $12x = 12(3) = 36$ (True).