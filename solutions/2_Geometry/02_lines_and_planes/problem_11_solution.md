# Exercise 11. Plane Containing a Line and a Point

## Question
We are asked to find the equation of the plane in $\mathbb{R}^3$ containing the line:
$$L : (x, y, z) = (1, 0, 2) + t(1, 1, -1), \quad t \in \mathbb{R}$$
and the point $P = (0, 2, 1)$, and then check that both the entire line and the point lie in the plane obtained.

## Solution

### 1. Constructing Two Non-Parallel Vectors in the Plane
From the parametric equation of $L$, we obtain a point on the line $Q = (1, 0, 2)$ and its direction vector:
$$v = (1, 1, -1)$$
Since both $Q$ and $P = (0, 2, 1)$ lie in the plane, the displacement vector $\vec{QP}$ also lies in the plane:
$$w = \vec{QP} = P - Q = (0 - 1, \; 2 - 0, \; 1 - 2) = (-1, 2, -1)$$
Note that $v$ and $w$ are linearly independent (not scalar multiples of each other, since $\frac{-1}{1} \neq \frac{2}{1}$).

### 2. Computing a Normal Vector via the Cross Product
Taking the cross product $n = v \times w$ produces a vector orthogonal to both $v$ and $w$, and thus normal to the plane:
$$n = (1, 1, -1) \times (-1, 2, -1) = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & -1 \\ -1 & 2 & -1 \end{vmatrix}$$
$$n = \big((1)(-1) - (-1)(2)\big)\mathbf{i} - \big((1)(-1) - (-1)(-1)\big)\mathbf{j} + \big((1)(2) - (1)(-1)\big)\mathbf{k}$$
$$n = (-1 + 2, \; -(-1 - 1), \; 2 + 1) = (1, 2, 3)$$

### 3. Writing the Equation of the Plane
Using the normal vector $n = (1, 2, 3)$ and the point $Q = (1, 0, 2)$ in $n \cdot (X - Q) = 0$:
$$1(x - 1) + 2(y - 0) + 3(z - 2) = 0 \implies x - 1 + 2y + 3z - 6 = 0 \implies x + 2y + 3z = 7$$

### Verification
We verify that both the point $P = (0, 2, 1)$ and every point on the line $L$ satisfy $x + 2y + 3z = 7$:
* **Checking the point $P = (0, 2, 1)$:**
  $$0 + 2(2) + 3(1) = 0 + 4 + 3 = 7 \quad (\text{True})$$
* **Checking the entire line $(x, y, z) = (1 + t, t, 2 - t)$ for arbitrary $t \in \mathbb{R}$:**
  $$(1 + t) + 2(t) + 3(2 - t) = 1 + t + 2t + 6 - 3t = 7 \quad (\text{True for every } t \in \mathbb{R})$$
  Both the point $P$ and the entire line $L$ lie in the plane $x + 2y + 3z = 7$.