# Exercise 1. Recognizing Curves from Canonical Form

## Question
We are asked to recognize the four curves given in canonical form:
1. $x^2 + y^2 = 9$
2. $\dfrac{x^2}{16} + \dfrac{y^2}{9} = 1$
3. $y^2 = 8x$
4. $\dfrac{x^2}{9} - \dfrac{y^2}{4} = 1$

For each curve, we must identify its most important geometric features, make a sketch, and explain which structural parts of the equation reveal the type of curve.

## Solution

### 1. Circle: $x^2 + y^2 = 9$
* **Recognition from the Equation:** Both $x^2$ and $y^2$ appear with **equal positive coefficients** ($1$) on the left-hand side and a positive constant ($9 > 0$) on the right-hand side, matching $(x - h)^2 + (y - k)^2 = r^2$.
* **Important Features:** Center at $(0, 0)$, radius $r = \sqrt{9} = 3$, and coordinate intercepts at $(\pm 3, 0)$ and $(0, \pm 3)$.
* **Sketch:**
```text
        y
        ^
      3 +---(0,3)---+
      / |           | \
  (-3,0)+-----O-----+(3,0)--> x
      \ |     0     | /
     -3 +---(0,-3)--+
```

### 2. Ellipse: $\dfrac{x^2}{16} + \dfrac{y^2}{9} = 1$
* **Recognition from the Equation:** It is the **sum** of $x^2$ and $y^2$ terms with **unequal positive denominators** ($16 \neq 9$) equal to $1$, matching $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.
* **Important Features:** Center at $(0, 0)$; horizontal semi-major axis $a = \sqrt{16} = 4$ and vertical semi-minor axis $b = \sqrt{9} = 3$; vertices at $(\pm 4, 0)$, co-vertices at $(0, \pm 3)$, and foci at $(\pm \sqrt{16 - 9}, 0) = (\pm \sqrt{7}, 0)$.
* **Sketch:**
```text
          y
          ^
        3 +----(0,3)----+
      /   |             |   \
  (-4,0)--+------O------+--(4,0)--> x
      \   |      0      |   /
       -3 +----(0,-3)---+
```

### 3. Parabola: $y^2 = 8x$
* **Recognition from the Equation:** Only **one variable ($y$) is squared** while the **other variable ($x$) is linear** (first degree), matching $y^2 = 4px$.
* **Important Features:** Vertex at $(0, 0)$, axis of symmetry along the $x$-axis ($y = 0$), opening to the **right** with $4p = 8 \implies p = 2$; focus at $(2, 0)$ and directrix $x = -2$.
* **Sketch:**
```text
          y
          ^       / (2,4)
          |     /
          |   /
  --------+--O----F(2,0)------> x
     x=-2 |   \
          |     \
          |       \ (2,-4)
```

### 4. Hyperbola: $\dfrac{x^2}{9} - \dfrac{y^2}{4} = 1$
* **Recognition from the Equation:** It is the **difference** of two squared terms (opposite signs for $x^2$ and $y^2$) equal to $1$, matching $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$.
* **Important Features:** Center at $(0, 0)$, horizontal transverse axis along the $x$-axis, semi-transverse axis $a = \sqrt{9} = 3$, semi-conjugate axis $b = \sqrt{4} = 2$; vertices at $(\pm 3, 0)$, foci at $(\pm \sqrt{9 + 4}, 0) = (\pm \sqrt{13}, 0)$, and asymptotes $y = \pm \frac{2}{3}x$.
* **Sketch:**
```text
           \     y     /
            \    ^    /
         \   \   |   /   /
  --------(--+---O---+--)--------> x
        (-3,0)   0    (3,0)
         /   /   |   \   \
            /    |    \
```

### Verification
We verify one key point on each curve directly in its equation:
* **Curve 1 at $(3, 0)$:** $3^2 + 0^2 = 9$ (True).
* **Curve 2 at $(4, 0)$:** $\frac{4^2}{16} + \frac{0^2}{9} = 1 + 0 = 1$ (True).
* **Curve 3 at $(2, 4)$:** $4^2 = 16 = 8(2)$ (True).
* **Curve 4 at $(3, 0)$:** $\frac{3^2}{9} - \frac{0^2}{4} = 1 - 0 = 1$ (True).