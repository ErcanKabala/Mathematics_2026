# Exercise 10. Projection of a Point onto a Plane

## Question
We need to find the orthogonal projection $P'$ of the point $P = (2, 1, 3)$ onto the plane $\Pi : x + y + z = 3$, and then find the reflection $P''$ of $P$ across this plane. Finally, we must check that the midpoint of the segment joining $P$ and $P''$ lies on the plane.

## Solution

### 1. Finding the Orthogonal Projection $P'$
The normal vector of the plane $\Pi : x + y + z = 3$ is $n = (1, 1, 1)$. The line $L_\perp$ passing through $P = (2, 1, 3)$ perpendicular to $\Pi$ has parametric equation:
$$L_\perp : (x, y, z) = (2, 1, 3) + t(1, 1, 1) = (2 + t, \; 1 + t, \; 3 + t)$$

The orthogonal projection $P'$ is the intersection of $L_\perp$ with $\Pi$. Substituting the parametric coordinates into $x + y + z = 3$ gives:
$$(2 + t) + (1 + t) + (3 + t) = 3 \implies 6 + 3t = 3 \implies 3t = -3 \implies t = -1$$

Substituting $t = -1$ back into $L_\perp$ yields the orthogonal projection:
$$P' = (2 - 1, \; 1 - 1, \; 3 - 1) = (1, 0, 2)$$

### 2. Finding the Reflection $P''$ Across the Plane
Because the orthogonal projection $P'$ is the exact midpoint of the segment connecting $P$ and its mirror reflection $P''$, we have $P' = \frac{P + P''}{2}$, or equivalently $P'' = 2P' - P$ (which corresponds to $t = 2(-1) = -2$ along $L_\perp$):
$$P'' = 2(1, 0, 2) - (2, 1, 3) = (2 - 2, \; 0 - 1, \; 4 - 3) = (0, -1, 1)$$

### Verification
We compute the midpoint $M$ of the segment joining $P = (2, 1, 3)$ and $P'' = (0, -1, 1)$:
$$M = \left( \frac{2 + 0}{2}, \; \frac{1 + (-1)}{2}, \; \frac{3 + 1}{2} \right) = (1, 0, 2) = P'$$
Now we substitute $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$:
$$1 + 0 + 2 = 3$$
The midpoint $M$ equals $P'$ and satisfies the plane equation, confirming both the projection and the reflection.