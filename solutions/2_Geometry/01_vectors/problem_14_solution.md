# Exercise 14. Closest Point on a Line

## Question
Given a point $P = (4, 1)$ in $\mathbb{R}^2$ and a line $L$ passing through the origin $O = (0, 0)$ with direction vector $v = (1, 2)$, we need to use orthogonal projection to find the closest point $Q$ on the line, compute the distance from $P$ to the line, and verify that the residual vector $\vec{QP}$ is perpendicular to the direction of the line.

## Solution

### 1. Finding the Closest Point $Q$ Using Projection
Let $u = \vec{OP} = (4, 1)$ be the position vector of $P$. Because the line $L$ passes through the origin with direction $v = (1, 2)$, the closest point $Q$ on $L$ to $P$ has position vector $\vec{OQ} = \operatorname{proj}_v u$:
$$\vec{OQ} = \operatorname{proj}_v u = \frac{u \cdot v}{v \cdot v} v$$

Computing the dot products:
$$u \cdot v = (4)(1) + (1)(2) = 4 + 2 = 6, \qquad v \cdot v = \|v\|^2 = 1^2 + 2^2 = 5$$

Substituting into the projection formula:
$$\vec{OQ} = \frac{6}{5}(1, 2) = \left(\frac{6}{5}, \; \frac{12}{5}\right)$$

Thus, the closest point on the line is **$Q = \left(\frac{6}{5}, \; \frac{12}{5}\right)$**.

### 2. Computing the Distance from $P$ to the Line
The perpendicular vector from the closest point $Q$ to $P$ is:
$$\vec{QP} = P - Q = (4, 1) - \left(\frac{6}{5}, \; \frac{12}{5}\right) = \left(\frac{20 - 6}{5}, \; \frac{5 - 12}{5}\right) = \left(\frac{14}{5}, \; -\frac{7}{5}\right)$$

The shortest distance from $P$ to $L$ is the Euclidean length of $\vec{QP}$:
$$d(P, L) = \|\vec{QP}\| = \sqrt{\left(\frac{14}{5}\right)^2 + \left(-\frac{7}{5}\right)^2} = \sqrt{\frac{196 + 49}{25}} = \frac{\sqrt{245}}{5} = \frac{7\sqrt{5}}{5}$$

### 3. Verifying Perpendicularity of $\vec{QP}$ to the Line Direction $v$
We compute the dot product $\vec{QP} \cdot v$:
$$\vec{QP} \cdot v = \left(\frac{14}{5}\right)(1) + \left(-\frac{7}{5}\right)(2) = \frac{14}{5} - \frac{14}{5} = 0$$
Since $\vec{QP} \cdot v = 0$, the segment $QP$ is perpendicular to the line $L$, confirming that $Q$ achieves the minimum distance.

### Verification
We verify the distance independently using the Cartesian line equation of $L$ ($y = 2x \iff 2x - y = 0$) and the point-to-line distance formula at $P = (4, 1)$:
$$d(P, L) = \frac{|2(4) - 1(1)|}{\sqrt{2^2 + (-1)^2}} = \frac{|8 - 1|}{\sqrt{5}} = \frac{7}{\sqrt{5}} = \frac{7\sqrt{5}}{5}$$
This matches $\|\vec{QP}\| = \frac{7\sqrt{5}}{5}$ exactly.