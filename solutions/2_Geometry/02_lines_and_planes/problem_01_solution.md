# Exercise 1. Line Through Two Points

## Question
We need to find the equation of the line in $\mathbb{R}^2$ passing through the points $A = (1, 2)$ and $B = (4, -1)$ in both **parametric form** and **general form**. Additionally, we must identify a direction vector and an example of a normal vector, and check that both points satisfy the equations obtained.

## Solution

### 1. Direction Vector and Parametric Form
A direction vector $v$ for the line passing through $A = (1, 2)$ and $B = (4, -1)$ is given by the displacement vector from $A$ to $B$:
$$v = \vec{AB} = B - A = (4 - 1, \; -1 - 2) = (3, -3)$$
*(Note: Any non-zero scalar multiple of $(3, -3)$, such as $d = (1, -1)$, is also a valid direction vector.)*

Using the base point $A = (1, 2)$ and direction vector $v = (3, -3)$, the vector-parametric equation of the line is:
$$(x, y) = (1, 2) + t(3, -3), \quad t \in \mathbb{R} \qquad \text{or} \qquad \begin{cases} x = 1 + 3t, \\ y = 2 - 3t, \end{cases} \quad t \in \mathbb{R}$$

### 2. General Form and Normal Vector
To convert to the general Cartesian form $ax + by + c = 0$, we eliminate the parameter $t$ by solving for $t$ in both coordinate equations:
$$t = \frac{x - 1}{3} \quad \text{and} \quad t = \frac{2 - y}{3}$$
Equating the two expressions for $t$ yields:
$$\frac{x - 1}{3} = \frac{2 - y}{3} \implies x - 1 = 2 - y \implies x + y - 3 = 0$$

From the coefficients of $x$ and $y$ in the general equation $1x + 1y - 3 = 0$, an example of a **normal vector** perpendicular to the line is:
$$n = (1, 1)$$

### Verification
We verify that both points $A = (1, 2)$ and $B = (4, -1)$ satisfy both equations, and that $n \perp v$:
* **General equation $x + y - 3 = 0$:**
  * At $A = (1, 2)$: $1 + 2 - 3 = 0$ (True).
  * At $B = (4, -1)$: $4 + (-1) - 3 = 0$ (True).
* **Parametric equation $(x, y) = (1 + 3t, 2 - 3t)$:**
  * Setting $t = 0$ gives $(1 + 0, 2 - 0) = (1, 2) = A$.
  * Setting $t = 1$ gives $(1 + 3, 2 - 3) = (4, -1) = B$.
* **Orthogonality of $n$ and $v$:** $n \cdot v = (1)(3) + (1)(-3) = 3 - 3 = 0$.