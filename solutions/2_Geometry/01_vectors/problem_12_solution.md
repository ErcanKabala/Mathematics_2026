# Exercise 12. A Normal Vector to a Plane

## Question
Given the three points $A = (1, 0, 2)$, $B = (2, 1, 0)$, and $C = (0, 3, 1)$ in $\mathbb{R}^3$, we need to construct two vectors lying in the plane determined by $A, B, C$, find a vector perpendicular to both (a normal vector to the plane), and check the perpendicularity using dot products.

## Solution

### 1. Constructing Two Vectors Lying in the Plane
Using $A = (1, 0, 2)$ as the base point, we construct two displacement vectors inside the plane:
$$u = \vec{AB} = B - A = (2 - 1, \; 1 - 0, \; 0 - 2) = (1, 1, -2)$$
$$v = \vec{AC} = C - A = (0 - 1, \; 3 - 0, \; 1 - 2) = (-1, 3, -1)$$
*(Note: $u$ and $v$ are non-parallel because their components are not proportional, so they uniquely determine a plane.)*

### 2. Finding a Normal Vector via the Cross Product
The cross product $n = u \times v$ produces a vector orthogonal to both $u$ and $v$, and hence perpendicular to the entire plane:
$$n = u \times v = (1, 1, -2) \times (-1, 3, -1) = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & -2 \\ -1 & 3 & -1 \end{vmatrix}$$
$$n = \big((1)(-1) - (-2)(3)\big)\mathbf{i} - \big((1)(-1) - (-2)(-1)\big)\mathbf{j} + \big((1)(3) - (1)(-1)\big)\mathbf{k}$$
$$n = (-1 + 6, \; -(-1 - 2), \; 3 + 1) = (5, 3, 4)$$

### 3. Checking Perpendicularity Using Dot Products
We check that $n = (5, 3, 4)$ has zero dot product with both $u = \vec{AB}$ and $v = \vec{AC}$:
* $n \cdot \vec{AB} = (5)(1) + (3)(1) + (4)(-2) = 5 + 3 - 8 = 0 \implies n \perp \vec{AB}$.
* $n \cdot \vec{AC} = (5)(-1) + (3)(3) + (4)(-1) = -5 + 9 - 4 = 0 \implies n \perp \vec{AC}$.

### Verification
We also verify that $n = (5, 3, 4)$ is perpendicular to the third side vector $\vec{BC} = C - B = (-2, 2, 1)$ of $\triangle ABC$:
$$n \cdot \vec{BC} = (5)(-2) + (3)(2) + (4)(1) = -10 + 6 + 4 = 0$$
This confirms that $n = (5, 3, 4)$ is orthogonal to every direction in the plane.