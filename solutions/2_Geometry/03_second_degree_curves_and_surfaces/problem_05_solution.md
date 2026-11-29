# Exercise 5. Hyperbola and Asymptotes

## Question
For the hyperbola given by:
$$\frac{x^2}{16} - \frac{y^2}{9} = 1$$
we need to find the intercepts with the $x$-axis, find the asymptotes, make a sketch, and explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Intercepts with the $x$-Axis
Comparing $\frac{x^2}{16} - \frac{y^2}{9} = 1$ with $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, we have $a = 4$ and $b = 3$. Setting $y = 0$ gives the $x$-intercepts (vertices):
$$\frac{x^2}{16} - 0 = 1 \implies x^2 = 16 \implies x = \pm 4 \implies (-4, 0) \text{ and } (4, 0)$$
*(Note: There are no $y$-intercepts because setting $x = 0$ yields $-\frac{y^2}{9} = 1$, which has no real solutions.)*

### 2. Equations of the Asymptotes
Replacing $1$ with $0$ on the right-hand side gives the pair of asymptotes $y = \pm \frac{b}{a}x$:
$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies \frac{y^2}{9} = \frac{x^2}{16} \implies y = \pm \frac{3}{4}x$$

### 3. Sketch and Asymptotic Behavior Far from the Center
* **Sketch:**
```text
        \         y         /
         \  y=-3/4x   y=3/4x
      \   \       |       /   /
  -----(---+------O------+---)-----> x
     (-4,0)       0       (4,0)
      /   /       |       \   \
         /        |        \
```
* **Why Asymptotes Describe Far-Field Behavior:** Solving the hyperbola equation for $y$ yields:
  $$y = \pm \frac{3}{4}\sqrt{x^2 - 16} = \pm \frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}}$$
  When the curve moves far from the center ($|x| \to \infty$), the fraction $\frac{16}{x^2}$ approaches $0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$. In other words, the constant $1$ on the right-hand side of $\frac{x^2}{16} - \frac{y^2}{9} = 1$ becomes negligible compared to the large terms $\frac{x^2}{16}$ and $\frac{y^2}{9}$, causing the hyperbola branches to hug the lines $y = \pm \frac{3}{4}x$ arbitrarily closely.

### Verification
We verify the vertical gap between the hyperbola and the upper asymptote $y_{\text{asym}} = \frac{3}{4}x$ in the first quadrant:
$$y_{\text{asym}} - y_{\text{hyp}} = \frac{3}{4}\left(x - \sqrt{x^2 - 16}\right) = \frac{3}{4} \cdot \frac{x^2 - (x^2 - 16)}{x + \sqrt{x^2 - 16}} = \frac{12}{x + \sqrt{x^2 - 16}}$$
As $x \to +\infty$, the denominator grows without bound, so $y_{\text{asym}} - y_{\text{hyp}} \to 0^+$, confirming both the asymptote formula and the far-field behavior.