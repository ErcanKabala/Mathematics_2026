# Exercise 13. Closest Point on a Plane

## Question
We need to find the point $Q$ on the plane $\Pi : x + 2y + 2z = 4$ that is closest to the external point $P = (3, 0, 0)$. We must also compute the distance between $P$ and $\Pi$, and check that the segment joining $P$ and $Q$ is perpendicular to the plane.

## Solution

### 1. Finding the Closest Point $Q$ on the Plane
The closest point $Q$ on $\Pi$ to $P$ is the orthogonal projection of $P$ onto $\Pi$. Using the normal vector $n = (1, 2, 2)$ of $\Pi$, the line through $P = (3, 0, 0)$ perpendicular to the plane is:
$$L_\perp : (x, y, z) = (3, 0, 0) + t(1, 2, 2) = (3 + t, \; 2t, \; 2t)$$

Intersecting $L_\perp$ with the plane equation $x + 2y + 2z = 4$:
$$(3 + t) + 2(2t) + 2(2t) = 4 \implies 3 + t + 4t + 4t = 4 \implies 3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}$$

Substituting $t = \frac{1}{9}$ back into $L_\perp$ yields the closest point $Q$:
$$Q = \left(3 + \frac{1}{9}, \; 2\left(\frac{1}{9}\right), \; 2\left(\frac{1}{9}\right)\right) = \left(\frac{28}{9}, \; \frac{2}{9}, \; \frac{2}{9}\right)$$

### 2. Computing the Distance
The distance from $P$ to $\Pi$ is the Euclidean length of the segment $\vec{PQ}$:
$$\vec{PQ} = Q - P = \left(\frac{28}{9} - 3, \; \frac{2}{9} - 0, \; \frac{2}{9} - 0\right) = \left(\frac{1}{9}, \; \frac{2}{9}, \; \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2)$$
$$\text{Distance} = \|\vec{PQ}\| = \frac{1}{9}\sqrt{1^2 + 2^2 + 2^2} = \frac{1}{9}\sqrt{9} = \frac{3}{9} = \frac{1}{3}$$

### 3. Checking Perpendicularity and Plane Membership
* **$Q$ lies on $\Pi$:** Substituting $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$ into $x + 2y + 2z = 4$ gives:
  $$\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28 + 4 + 4}{9} = \frac{36}{9} = 4$$
* **Segment $PQ$ is perpendicular to $\Pi$:** Because $\vec{PQ} = \frac{1}{9}(1, 2, 2) = \frac{1}{9}n$ is a scalar multiple of the plane's normal vector $n = (1, 2, 2)$, the segment joining $P$ and $Q$ is perpendicular to the plane.

### Verification
We verify the distance independently using the point-to-plane distance formula:
$$d(P, \Pi) = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|3 - 4|}{\sqrt{9}} = \frac{|-1|}{3} = \frac{1}{3}$$
This matches $\|\vec{PQ}\| = \frac{1}{3}$, confirming our result.