# Exercise 12. Intersection Line of Two Planes

## Question
We need to find a parametric equation of the line $L$ that is the intersection of the two planes:
$$\Pi_1 : x + y + z = 3, \quad \Pi_2 : x - y + z = 1$$
We must find the direction vector of $L$ in two ways — first from the system of equations, and second from the cross product of the normal vectors — and compare the results.

## Solution

### 1. Finding a Parametric Equation and Direction Vector from the System of Equations
Points $(x, y, z)$ on the intersection line satisfy both plane equations simultaneously:
$$\begin{cases} x + y + z = 3, & \text{(1)} \\ x - y + z = 1. & \text{(2)} \end{cases}$$

Subtracting equation (2) from equation (1) eliminates both $x$ and $z$:
$$(x + y + z) - (x - y + z) = 3 - 1 \implies 2y = 2 \implies y = 1$$
Substituting $y = 1$ back into equation (1) gives $x + 1 + z = 3$, or $x = 2 - z$. Choosing $z = t \in \mathbb{R}$ as a free parameter yields the parametric equation of the intersection line:
$$L : (x, y, z) = (2 - t, \; 1, \; t) = (2, 1, 0) + t(-1, 0, 1), \quad t \in \mathbb{R}$$
From this parametric representation, the direction vector obtained from the linear system is:
$$v_1 = (-1, 0, 1)$$

### 2. Finding the Direction Vector via the Cross Product of Normal Vectors
The normal vectors of $\Pi_1$ and $\Pi_2$ are $n_1 = (1, 1, 1)$ and $n_2 = (1, -1, 1)$. Because the intersection line $L$ lies inside both planes, its direction must be perpendicular to both $n_1$ and $n_2$, so $v_2 = n_1 \times n_2$ gives a direction vector for $L$:
$$v_2 = n_1 \times n_2 = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{vmatrix} = \big(1 - (-1)\big)\mathbf{i} - (1 - 1)\mathbf{j} + (-1 - 1)\mathbf{k} = (2, 0, -2)$$

### 3. Comparison of the Results
Comparing the two vectors shows that:
$$v_2 = (2, 0, -2) = -2(-1, 0, 1) = -2v_1$$
Both methods produce parallel (collinear) direction vectors that differ only by a non-zero scalar factor of $-2$. Since any non-zero scalar multiple of a direction vector spans the exact same line through $(2, 1, 0)$, both approaches describe the exact same geometric line.

### Verification
We verify that every point $(x, y, z) = (2 - t, 1, t)$ on $L$ lies on both planes for all $t \in \mathbb{R}$:
* **In $\Pi_1$:** $(2 - t) + 1 + t = 3$ (True).
* **In $\Pi_2$:** $(2 - t) - 1 + t = 1$ (True).