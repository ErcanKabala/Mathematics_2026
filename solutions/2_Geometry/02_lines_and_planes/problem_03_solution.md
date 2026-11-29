# Exercise 3. Plane Through a Point with a Given Normal Vector

## Question
We are asked to find the equation of the plane in $\mathbb{R}^3$ passing through the point $P = (1, -2, 3)$ and perpendicular to the normal vector $n = (2, 1, -1)$. Then, we must check the result by substituting the point $P$ and explain the geometric role of the normal vector.

## Solution

### 1. Finding the Equation of the Plane
A point $X = (x, y, z)$ lies on the plane through $P = (x_0, y_0, z_0)$ with normal vector $n = (a, b, c)$ if and only if $n \cdot (X - P) = 0$:
$$a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$$

Substituting $P = (1, -2, 3)$ and $n = (2, 1, -1)$ into this point-normal equation gives:
$$2(x - 1) + 1(y - (-2)) - 1(z - 3) = 0$$
$$2(x - 1) + (y + 2) - (z - 3) = 0$$
$$2x - 2 + y + 2 - z + 3 = 0 \implies 2x + y - z + 3 = 0 \quad (\text{or } 2x + y - z = -3)$$

### 2. Role of the Normal Vector
The normal vector $n = (2, 1, -1)$ fixes the **orientation (tilt)** of the plane in three-dimensional space. Every vector $\vec{PX} = (x - 1, y + 2, z - 3)$ connecting the fixed point $P$ to any other point $X$ in the plane lies entirely inside the plane, and therefore must be perpendicular (orthogonal) to $n$. The dot-product condition $n \cdot \vec{PX} = 0$ selects precisely those points $X$ in $\mathbb{R}^3$ whose displacement from $P$ has zero component along $n$.

### Verification
We verify the plane equation $2x + y - z + 3 = 0$ by substituting the coordinates of $P = (1, -2, 3)$:
$$2(1) + (-2) - (3) + 3 = 2 - 2 - 3 + 3 = 0$$
The equation holds identically, confirming that $P$ lies on the plane.