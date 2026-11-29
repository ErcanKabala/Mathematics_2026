# Exercise 7. A Line Relative to a Plane

## Question
For the line $L$ and the plane $\Pi$ in $\mathbb{R}^3$:
$$L : (x, y, z) = (1, 1, 0) + t(1, -1, 0), \quad \Pi : x + y + z = 2$$
we must determine whether the line intersects the plane at one point, is parallel to it (with no intersection), or lies entirely in it, and explain the role of the dot product of the direction vector and the normal vector.

## Solution

### 1. Role of the Dot Product $n \cdot v$
From the given equations, we extract:
* Base point and direction vector of $L$: $P_0 = (1, 1, 0)$ and $v = (1, -1, 0)$.
* Normal vector of $\Pi$: $n = (1, 1, 1)$.

The dot product $n \cdot v$ measures how much the direction of the line moves along the normal direction perpendicular to the plane:
* If $n \cdot v \neq 0$, the line cuts across the plane at a single unique point.
* If $n \cdot v = 0$, the direction vector $v$ is perpendicular to $n$, meaning the line moves strictly parallel to the plane (never approaching or leaving it).

Computing $n \cdot v$ for our data:
$$n \cdot v = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0$$
Since $n \cdot v = 0$, the line $L$ is parallel to the plane $\Pi$ (either strictly parallel with zero common points, or completely contained inside $\Pi$).

### 2. Checking Whether $L$ Lies in $\Pi$
Because $L$ never changes its perpendicular distance to $\Pi$, it lies in $\Pi$ if and only if its base point $P_0 = (1, 1, 0)$ satisfies the plane equation $x + y + z = 2$. Substituting $P_0$ into $\Pi$:
$$1 + 1 + 0 = 2$$
Since the equation holds, $P_0$ lies on $\Pi$, and therefore **the entire line $L$ lies in the plane $\Pi$**.

### Verification
We verify that every point on $L$ satisfies the equation of $\Pi$ by substituting the general parametric coordinates $(x, y, z) = (1 + t, 1 - t, 0)$ into $x + y + z = 2$:
$$(1 + t) + (1 - t) + 0 = 2 + t - t = 2$$
Since $2 = 2$ holds identically for all $t \in \mathbb{R}$, every point of $L$ is contained in $\Pi$.