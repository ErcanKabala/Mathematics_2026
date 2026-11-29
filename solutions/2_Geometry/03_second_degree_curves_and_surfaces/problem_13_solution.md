# Exercise 13. Intersection of a Sphere and a Plane

## Question
Given the sphere:
$$x^2 + y^2 + z^2 = 25$$
and the horizontal plane $z = 3$, we need to find the equation of the intersection curve and its radius, and then describe what happens for a general horizontal plane $z = c$ depending on the value of $c$.

## Solution

### 1. Intersection of the Sphere with $z = 3$
Substituting $z = 3$ into the sphere equation $x^2 + y^2 + z^2 = 25$ gives:
$$x^2 + y^2 + 3^2 = 25 \implies x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16$$

* **Equation of the intersection curve:**
  $$\begin{cases} x^2 + y^2 = 16, \\ z = 3 \end{cases}$$
* **Geometric description and radius:** This intersection is a **circle** lying in the horizontal plane $z = 3$, centered at $(0, 0, 3)$, with radius:
  $$r = \sqrt{16} = 4$$

### 2. Behavior for a General Plane $z = c$ Depending on $c$
The sphere $x^2 + y^2 + z^2 = 25$ is centered at $(0, 0, 0)$ with radius $R = 5$. Substituting $z = c$ yields:
$$x^2 + y^2 = 25 - c^2$$
The intersection splits into three cases depending on $|c|$ compared to $R = 5$:
1. **$|c| < 5$ ($-5 < c < 5$):** Here $25 - c^2 > 0$, so the plane cuts through the interior of the sphere. The intersection is a **circle** in the plane $z = c$ centered at $(0, 0, c)$ with radius $r(c) = \sqrt{25 - c^2}$ (achieving its maximum radius $r = 5$ at the equator $c = 0$ and shrinking as $|c|$ approaches $5$).
2. **$|c| = 5$ ($c = 5$ or $c = -5$):** Here $25 - c^2 = 0$, giving $x^2 + y^2 = 0$. The plane is **tangent** to the sphere, and the intersection degenerates to a **single point** — the north pole $(0, 0, 5)$ when $c = 5$, or the south pole $(0, 0, -5)$ when $c = -5$ (radius $r = 0$).
3. **$|c| > 5$ ($c > 5$ or $c < -5$):** Here $25 - c^2 < 0$, so $x^2 + y^2 = 25 - c^2$ has no real solutions. The plane misses the sphere completely and the intersection is **empty ($\emptyset$)**.

### Verification
We check a point on the $z = 3$ intersection circle, such as $(4, 0, 3)$ (since $4^2 + 0^2 = 16$), in the sphere equation:
$$4^2 + 0^2 + 3^2 = 16 + 0 + 9 = 25$$
Likewise, testing $c = 5$ gives $(0, 0, 5)$ with $0^2 + 0^2 + 5^2 = 25$, confirming our results.