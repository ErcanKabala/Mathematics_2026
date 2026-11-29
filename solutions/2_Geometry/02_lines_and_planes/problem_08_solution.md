# Exercise 8. Intersection Point of a Line and a Plane

## Question
We are asked to find the intersection point of the line:
$$L : (x, y, z) = (1, 0, 2) + t(1, 2, -1), \quad t \in \mathbb{R}$$
with the plane $\Pi : x + y + z = 4$, and check the result by substituting it into both descriptions.

## Solution

### 1. Solving for the Intersection Parameter $t$
Writing the parametric coordinates of an arbitrary point on the line $L$:
$$x = 1 + t, \quad y = 2t, \quad z = 2 - t$$

Substituting these expressions into the plane equation $x + y + z = 4$ gives a single linear equation in $t$:
$$(1 + t) + (2t) + (2 - t) = 4$$
$$3 + 2t = 4 \implies 2t = 1 \implies t = \frac{1}{2}$$

### 2. Finding the Coordinates of the Intersection Point
Substituting $t = \frac{1}{2}$ back into the parametric equations of $L$ yields the intersection point $Q$:
$$Q = \left(1 + \frac{1}{2}, \; 2\left(\frac{1}{2}\right), \; 2 - \frac{1}{2}\right) = \left(\frac{3}{2}, \; 1, \; \frac{3}{2}\right)$$

### Verification
We check that $Q = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$ satisfies both the line description and the plane description:
* **Line description:** Evaluating $(1, 0, 2) + t(1, 2, -1)$ at $t = \frac{1}{2}$ gives:
  $$(1, 0, 2) + \left(\frac{1}{2}, 1, -\frac{1}{2}\right) = \left(\frac{3}{2}, 1, \frac{3}{2}\right) = Q$$
* **Plane description:** Substituting $x = \frac{3}{2}$, $y = 1$, $z = \frac{3}{2}$ into $x + y + z = 4$ gives:
  $$\frac{3}{2} + 1 + \frac{3}{2} = 3 + 1 = 4$$
  Both descriptions are satisfied identically, confirming the intersection point.