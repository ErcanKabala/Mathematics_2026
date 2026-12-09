# Exercise 9. One-Sided Limits and an Asymptote

## Question
We need to analyze the left-hand and right-hand limits of the function:
$$f(x) = \frac{1}{x - 2}$$
as $x \to 2$, determine whether the two-sided limit exists, interpret the result on a sketch of the graph, and identify the vertical asymptote.

## Solution

### 1. Analyzing the Left-Hand and Right-Hand Limits
* **Left-hand limit ($x \to 2^-$):** When $x$ approaches $2$ from the left ($x < 2$), the denominator $x - 2$ is **strictly negative** and approaches $0$ ($x - 2 \to 0^-$). Dividing $1$ by a tiny negative number yields a large negative number:
  $$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty$$

* **Right-hand limit ($x \to 2^+$):** When $x$ approaches $2$ from the right ($x > 2$), the denominator $x - 2$ is **strictly positive** and approaches $0$ ($x - 2 \to 0^+$). Dividing $1$ by a tiny positive number yields a large positive number:
  $$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty$$

### 2. Existence of the Two-Sided Limit and Vertical Asymptote
* **Two-sided limit:** $\lim_{x \to 2} \frac{1}{x - 2}$ **does not exist**, both because the function is unbounded near $x = 2$ and because the two one-sided limits diverge in opposite directions ($-\infty \neq +\infty$).
* **Vertical asymptote:** Because at least one one-sided limit at $x = 2$ is infinite, the vertical line **$x = 2$** is a vertical asymptote of the graph.

### 3. Sketch and Geometric Interpretation
Geometrically, the line $x = 2$ acts as a vertical barrier that the curve approaches arbitrarily closely without ever touching: to the left of $x = 2$, the curve plunges downward toward $-\infty$, while to the right of $x = 2$, it shoots upward toward $+\infty$:
```text
                y
                ^   | +inf
                |   | /
                |   |/
  --------------+---x=2------------> x
               /|   |
              / |   |
          -inf  |   |
```

### Verification
Checking values close to $x = 2$ from each side confirms the signs and unbounded growth:
* Left side ($x = 1.999$): $f(1.999) = \frac{1}{1.999 - 2} = \frac{1}{-0.001} = -1000$ (large negative).
* Right side ($x = 2.001$): $f(2.001) = \frac{1}{2.001 - 2} = \frac{1}{0.001} = +1000$ (large positive).