# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question
Let a line $L$ and a plane $\Pi$ in $\mathbb{R}^3$ be given in vector form by:
$$L : x = p + tv \quad (v \neq 0, \; t \in \mathbb{R}), \qquad \Pi : n \cdot x = d \quad (n \neq 0)$$
We need to state the exact algebraic and geometric conditions distinguishing the three possible relative positions — **one intersection point**, **parallel with no common points**, and **the line contained in the plane** — and illustrate each case with a simple numerical example.

## Solution

### 1. Deriving the Classification Criterion
To find all points common to both $L$ and $\Pi$, we substitute $x = p + tv$ into the plane equation $n \cdot x = d$:
$$n \cdot (p + tv) = d \implies n \cdot p + t(n \cdot v) = d \implies (n \cdot v)t = d - n \cdot p$$
The number of solutions for the parameter $t \in \mathbb{R}$ depends completely on whether $n \cdot v$ is zero and whether $p$ satisfies $n \cdot p = d$:

1. **Case 1: One intersection point (Transverse intersection).**
   * **Condition:** **$n \cdot v \neq 0$**.
   * **Explanation:** The direction vector $v$ is not orthogonal to the plane's normal vector $n$, so the line crosses the plane at a single unique parameter $t = \frac{d - n \cdot p}{n \cdot v}$.
   * **Numerical Example:** Let $\Pi : z = 0$ (where $n = (0, 0, 1)$ and $d = 0$) and let $L : (x, y, z) = (0, 0, 1) + t(0, 0, 1)$ (where $p = (0, 0, 1)$ and $v = (0, 0, 1)$). Here $n \cdot v = (0, 0, 1) \cdot (0, 0, 1) = 1 \neq 0$, so $L$ intersects $\Pi$ at the unique point $(0, 0, 0)$ (corresponding to $t = -1$).

2. **Case 2: Parallel with no common points (Strictly parallel).**
   * **Condition:** **$n \cdot v = 0$ and $n \cdot p \neq d$**.
   * **Explanation:** Since $n \cdot v = 0$, the direction vector $v$ is orthogonal to $n$ (so $L$ is parallel to $\Pi$), while $n \cdot p \neq d$ means the base point $p$ does not lie in $\Pi$. The equation becomes $0 \cdot t = d - n \cdot p \neq 0$, which has no solution for $t$.
   * **Numerical Example:** Keep $\Pi : z = 0$ ($n = (0, 0, 1), d = 0$) and take $L : (x, y, z) = (0, 0, 1) + t(1, 0, 0)$ ($p = (0, 0, 1), v = (1, 0, 0)$). Here $n \cdot v = 0$, while $n \cdot p = 1 \neq 0 = d$, so $L$ stays at height $z = 1$ and has no common points with $z = 0$.

3. **Case 3: The line is contained in the plane ($L \subset \Pi$).**
   * **Condition:** **$n \cdot v = 0$ and $n \cdot p = d$**.
   * **Explanation:** Since $n \cdot v = 0$, the line is parallel to the plane, and since $n \cdot p = d$, its base point $p$ lies on the plane. The equation becomes $0 \cdot t = 0$, which is satisfied by every real number $t \in \mathbb{R}$, meaning every point of $L$ lies in $\Pi$.
   * **Numerical Example:** Keep $\Pi : z = 0$ ($n = (0, 0, 1), d = 0$) and take $L : (x, y, z) = (1, 2, 0) + t(1, 0, 0)$ ($p = (1, 2, 0), v = (1, 0, 0)$). Here $n \cdot v = 0$ and $n \cdot p = 0 = d$, so every point $(1 + t, 2, 0)$ lies in $z = 0$.

### Verification
We verify all three numerical examples directly against $\Pi : z = 0$:
* **Example 1:** $(0, 0, 1) + (-1)(0, 0, 1) = (0, 0, 0)$, which has $z = 0$ (unique intersection).
* **Example 2:** $(0, 0, 1) + t(1, 0, 0) = (t, 0, 1)$, which has $z = 1 \neq 0$ for all $t \in \mathbb{R}$ (no intersection).
* **Example 3:** $(1, 2, 0) + t(1, 0, 0) = (1 + t, 2, 0)$, which has $z = 0$ for all $t \in \mathbb{R}$ (contained in $\Pi$).