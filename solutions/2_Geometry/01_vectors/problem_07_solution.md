# Exercise 7. Linear Dependence Without Heavy Computation

## Question
Given the three vectors in $\mathbb{R}^3$:
$$u = (1, 2, 3), \qquad v = (2, 4, 6), \qquad w = (0, 1, 1)$$
we need to identify a specific relation between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Solution

### 1. Relation Between $u$ and $v$
Comparing the coordinates of $u = (1, 2, 3)$ and $v = (2, 4, 6)$, we observe that every component of $v$ is exactly twice the corresponding component of $u$:
$$v = (2, 4, 6) = 2(1, 2, 3) = 2u$$
Thus, $u$ and $v$ are **collinear (scalar multiples of each other)**.

### 2. Linear Independence Decision
**No**, the three vectors $u, v, w$ **cannot be linearly independent**; they are **linearly dependent**.

### 3. Why No Long Calculation Is Needed
By definition, a set of vectors $\{u, v, w\}$ is linearly dependent if there exist scalars $c_1, c_2, c_3$, not all zero, such that:
$$c_1 u + c_2 v + c_3 w = 0$$
Because $v = 2u$, we can immediately construct a non-trivial linear combination equal to the zero vector by setting $c_1 = 2$, $c_2 = -1$, and $c_3 = 0$:
$$2u - 1v + 0w = 2(1, 2, 3) - (2, 4, 6) + (0, 0, 0) = (0, 0, 0)$$
Whenever a set of vectors contains two proportional vectors (or a subset that is already linearly dependent), the entire set is automatically linearly dependent regardless of the remaining vectors. Therefore, there is no need to compute a $3 \times 3$ determinant or perform Gaussian elimination.

### Verification
Checking the determinant of the matrix formed by $u, v, w$ confirms this immediately: since the second row $(2, 4, 6)$ is twice the first row $(1, 2, 3)$, $\det \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 0 & 1 & 1 \end{pmatrix} = 0$.