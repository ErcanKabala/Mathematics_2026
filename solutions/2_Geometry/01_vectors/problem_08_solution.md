# Exercise 8. Linear Combination and Checking the Result

## Question
We need to check whether the vector $w = (5, 1)$ can be written as a linear combination:
$$w = au + bv$$
where $u = (1, 1)$ and $v = (2, -1)$. If so, we must find the scalars $a$ and $b$, reconstruct $w$ from them, and explain the geometric meaning of the existence of such coefficients.

## Solution

### 1. Solving for the Coefficients $a$ and $b$
Substituting $w = (5, 1)$, $u = (1, 1)$, and $v = (2, -1)$ into $au + bv = w$ gives:
$$a(1, 1) + b(2, -1) = (5, 1) \implies (a + 2b, \; a - b) = (5, 1)$$

Equating corresponding coordinates yields a linear system of two equations in two unknowns:
$$\begin{cases} a + 2b = 5, & \text{(1)} \\ a - b = 1. & \text{(2)} \end{cases}$$

Subtracting equation (2) from equation (1) eliminates $a$:
$$(a + 2b) - (a - b) = 5 - 1 \implies 3b = 4 \implies b = \frac{4}{3}$$

Substituting $b = \frac{4}{3}$ back into equation (2):
$$a - \frac{4}{3} = 1 \implies a = 1 + \frac{4}{3} = \frac{7}{3}$$

Therefore, $w$ **can** be expressed as $w = au + bv$ with **$a = \frac{7}{3}$** and **$b = \frac{4}{3}$**.

### 2. Reconstructing $w$
Using $a = \frac{7}{3}$ and $b = \frac{4}{3}$:
$$au + bv = \frac{7}{3}(1, 1) + \frac{4}{3}(2, -1) = \left(\frac{7}{3}, \frac{7}{3}\right) + \left(\frac{8}{3}, -\frac{4}{3}\right) = \left(\frac{7 + 8}{3}, \; \frac{7 - 4}{3}\right) = \left(\frac{15}{3}, \frac{3}{3}\right) = (5, 1) = w$$

### 3. Geometric Meaning of the Existence of $a$ and $b$
Because $u = (1, 1)$ and $v = (2, -1)$ point in two non-parallel directions in $\mathbb{R}^2$, they span the entire two-dimensional plane (forming a basis for $\mathbb{R}^2$). Geometrically, the existence of unique scalars $a = \frac{7}{3}$ and $b = \frac{4}{3}$ means that we can reach the endpoint of $w = (5, 1)$ from the origin by moving $\frac{7}{3}$ steps along the direction of $u$ and $\frac{4}{3}$ steps along the direction of $v$ — equivalently, $w$ is the main diagonal of the parallelogram formed by the scaled vectors $\frac{7}{3}u$ and $\frac{4}{3}v$.

### Verification
Both coordinate equations hold identically for $(a, b) = \left(\frac{7}{3}, \frac{4}{3}\right)$:
* First coordinate: $\frac{7}{3} + 2\left(\frac{4}{3}\right) = \frac{15}{3} = 5$.
* Second coordinate: $\frac{7}{3} - \frac{4}{3} = \frac{3}{3} = 1$.