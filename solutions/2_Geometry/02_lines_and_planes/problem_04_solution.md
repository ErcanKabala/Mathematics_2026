# Exercise 4. Plane Through Three Points

## Question
We need to find the equation of the plane in $\mathbb{R}^3$ passing through the three points:
$$A = (1, 0, 0), \quad B = (0, 1, 0), \quad C = (0, 0, 1)$$
We must first construct two vectors lying in the plane, then use their cross product to obtain a normal vector, and finally check the resulting equation on all three points.

## Solution

### 1. Constructing Two Vectors in the Plane
Using $A = (1, 0, 0)$ as the base point, we form two displacement vectors lying inside the plane:
$$u = \vec{AB} = B - A = (0 - 1, \; 1 - 0, \; 0 - 0) = (-1, 1, 0)$$
$$w = \vec{AC} = C - A = (0 - 1, \; 0 - 0, \; 1 - 0) = (-1, 0, 1)$$

### 2. Finding a Normal Vector via the Cross Product
Since both $u$ and $w$ lie in the plane, their cross product $n = u \times w$ is orthogonal to both vectors and therefore perpendicular to the plane:
$$n = u \times w = (-1, 1, 0) \times (-1, 0, 1) = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ -1 & 1 & 0 \\ -1 & 0 & 1 \end{vmatrix}$$
$$n = \big((1)(1) - (0)(0)\big)\mathbf{i} - \big((-1)(1) - (0)(-1)\big)\mathbf{j} + \big((-1)(0) - (1)(-1)\big)\mathbf{k}$$
$$n = (1, \; -(-1), \; 1) = (1, 1, 1)$$

### 3. Writing the Equation of the Plane
Using the normal vector $n = (1, 1, 1)$ and the point $A = (1, 0, 0)$ in the point-normal equation $n \cdot (X - A) = 0$:
$$1(x - 1) + 1(y - 0) + 1(z - 0) = 0 \implies x + y + z - 1 = 0 \quad (\text{or } x + y + z = 1)$$

### Verification
We check that all three given points satisfy the plane equation $x + y + z = 1$, and that $n$ is orthogonal to both $u$ and $w$:
* **At $A = (1, 0, 0)$:** $1 + 0 + 0 = 1$ (True).
* **At $B = (0, 1, 0)$:** $0 + 1 + 0 = 1$ (True).
* **At $C = (0, 0, 1)$:** $0 + 0 + 1 = 1$ (True).
* **Orthogonality checks:** $n \cdot u = 1(-1) + 1(1) + 1(0) = 0$ and $n \cdot w = 1(-1) + 1(0) + 1(1) = 0$.