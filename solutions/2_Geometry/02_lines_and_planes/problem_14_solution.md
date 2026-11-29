# Exercise 14. Contrast: Intersection and Parallelism

## Question
From the point $P = (0, 0, 1)$, two lines are drawn with direction vectors:
$$v_1 = (2, 1, -1), \quad v_2 = (2, 1, 0)$$
We need to analyze the position of each line relative to the plane $\Pi : z = 0$. For the line that intersects the plane, we must find the intersection point; for the other line, we must explain how to recognize parallelism without solving an equation.

## Solution

### 1. Analyzing the First Line ($v_1 = (2, 1, -1)$)
The first line has parametric equation:
$$L_1 : (x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t, \; t, \; 1 - t), \quad t \in \mathbb{R}$$
The plane $\Pi : z = 0$ has normal vector $n = (0, 0, 1)$. Computing the dot product $n \cdot v_1$:
$$n \cdot v_1 = (0)(2) + (0)(1) + (1)(-1) = -1 \neq 0$$
Because $n \cdot v_1 \neq 0$, $L_1$ is not parallel to $\Pi$ and **intersects the plane at a single unique point**.

* **Finding the intersection point:** Setting $z = 0$ in the third coordinate of $L_1$ gives:
  $$1 - t = 0 \implies t = 1$$
  Substituting $t = 1$ into $L_1$ yields the intersection point:
  $$Q = (2(1), \; 1(1), \; 1 - 1) = (2, 1, 0)$$

### 2. Analyzing the Second Line ($v_2 = (2, 1, 0)$)
The second line has parametric equation:
$$L_2 : (x, y, z) = (0, 0, 1) + s(2, 1, 0) = (2s, \; s, \; 1), \quad s \in \mathbb{R}$$
Here $n \cdot v_2 = (0)(2) + (0)(1) + (1)(0) = 0$, and the base point $P = (0, 0, 1)$ has $z = 1 \neq 0$. Thus, $L_2$ is **strictly parallel** to the plane $z = 0$ and has no common points with it.

* **Recognizing parallelism without solving an equation:** The plane $z = 0$ is the horizontal $xy$-plane (all points at height $z = 0$), and its normal vector is $n = (0, 0, 1)$. Because the third component of $v_2 = (2, 1, 0)$ is $0$, moving along $L_2$ changes only the $x$- and $y$-coordinates while keeping the $z$-coordinate completely constant. Since $L_2$ starts at $P = (0, 0, 1)$ at height $z = 1$, every point on $L_2$ remains at constant height $z = 1$ parallel to $z = 0$, immediately showing without any equation solving that $L_2$ is parallel to the plane and never meets it.

### Verification
We verify both conclusions directly:
* **Line 1:** At $t = 1$, $L_1$ passes through $(2, 1, 0)$, whose $z$-coordinate is $0$, confirming it lies on $z = 0$.
* **Line 2:** For every $s \in \mathbb{R}$, the point $(2s, s, 1)$ has $z$-coordinate $1 \neq 0$, confirming zero intersection points with $z = 0$.