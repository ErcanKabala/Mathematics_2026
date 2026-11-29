# Exercise 6. Angle Between Planes

## Question
Given the two planes in $\mathbb{R}^3$:
$$\Pi_1 : x + y + z = 1, \quad \Pi_2 : x - y = 2$$
we need to first use their normal vectors to decide whether the planes are parallel. If they are not parallel, we must compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Solution

### 1. Checking Parallelism Using Normal Vectors
Reading off the coefficients of $x, y, z$ in each plane equation gives their respective normal vectors:
$$n_1 = (1, 1, 1), \quad n_2 = (1, -1, 0)$$
Two planes are parallel if and only if their normal vectors are scalar multiples of each other. Comparing components, $\frac{1}{1} \neq \frac{1}{-1}$ (and the third component of $n_2$ is $0$ while that of $n_1$ is $1$), so $n_1$ and $n_2$ are not proportional. Therefore, **the planes $\Pi_1$ and $\Pi_2$ are not parallel**.

### 2. Computing the Angle Between the Planes
The acute (or right) angle $\theta \in \left[0, \frac{\pi}{2}\right]$ between two planes equals the angle between their normal vectors, which satisfies:
$$\cos\theta = \frac{\vert{}n_1 \cdot n_2\vert{}}{\Vert{}n_1\Vert{} \, \Vert{}n_2\Vert{}}$$

Computing the dot product and magnitudes:
* $n_1 \cdot n_2 = (1)(1) + (1)(-1) + (1)(0) = 1 - 1 + 0 = 0$.
* $\Vert{}n_1\Vert{} = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}$.
* $\Vert{}n_2\Vert{} = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}$.

Substituting these into the cosine formula gives:
$$\cos\theta = \frac{\vert{}0\vert{}}{\sqrt{3}\sqrt{2}} = 0 \implies \theta = \frac{\pi}{2} \quad (\text{or } 90^\circ)$$
Thus, the two planes are **perpendicular (orthogonal)** to each other.

### 3. Why Normal Vectors Alone Are Enough
The constant terms on the right-hand sides ($1$ and $2$) only shift the planes parallel to themselves without changing their tilt, whereas the normal vectors $n_1$ and $n_2$ completely determine the spatial orientation of each plane. If we view the two intersecting planes in a cross-sectional plane perpendicular to their line of intersection, the normals $n_1$ and $n_2$ are obtained by rotating the two planes' cross-sectional lines by $90^\circ$ in the same direction. Rotating two lines by the same angle preserves the angle between them, so the dihedral angle between the planes is identical to the angle between their normal vectors.

### Verification
We can verify that the planes are perpendicular by finding two vectors along the planes perpendicular to their line of intersection: the line of intersection has direction $n_1 \times n_2 = (1, 1, -2)$. Inside $\Pi_1$, the vector $u_1 = n_1 \times (1, 1, -2) = (-3, 3, 0)$ is perpendicular to the intersection line, and inside $\Pi_2$, $u_2 = n_2 \times (1, 1, -2) = (2, 2, 2)$ is perpendicular to the intersection line. Their dot product is $u_1 \cdot u_2 = (-3)(2) + (3)(2) + (0)(2) = 0$, confirming $\theta = 90^\circ$.