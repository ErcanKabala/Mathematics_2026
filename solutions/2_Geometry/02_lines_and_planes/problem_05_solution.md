# Exercise 5. Relative Position of Two Lines

## Question
We need to analyze the relative position of the two lines in $\mathbb{R}^3$:
$$L_1 : (x, y, z) = (1, 1, 0) + t(1, 2, 1), \quad t \in \mathbb{R}$$
$$L_2 : (x, y, z) = (2, 0, 1) + s(0, 1, -1), \quad s \in \mathbb{R}$$
If they intersect, we must find the intersection point; if not, we must determine whether they are parallel or skew, and justify our classification.

## Solution

### 1. Checking Whether the Lines Are Parallel
From the parametric equations, the direction vectors of $L_1$ and $L_2$ are:
$$v_1 = (1, 2, 1), \quad v_2 = (0, 1, -1)$$
Two lines are parallel if and only if their direction vectors are scalar multiples of each other ($v_1 = k v_2$ for some $k \in \mathbb{R}$). Here, the first component of $v_1$ is $1 \neq 0$ whereas the first component of $v_2$ is $0$, so no such scalar $k$ exists. Thus, **$L_1$ and $L_2$ are not parallel**.

### 2. Checking Whether the Lines Intersect
To test for an intersection point, we equate the $x$-, $y$-, and $z$-coordinates of $L_1$ and $L_2$:
$$\begin{cases} 1 + t = 2, & \text{(1)} \\ 1 + 2t = s, & \text{(2)} \\ t = 1 - s. & \text{(3)} \end{cases}$$

* From equation (1): $1 + t = 2 \implies t = 1$.
* Substituting $t = 1$ into equation (2): $s = 1 + 2(1) = 3$.
* Substituting $t = 1$ and $s = 3$ into equation (3) to check consistency:
  * Left-hand side: $t = 1$.
  * Right-hand side: $1 - s = 1 - 3 = -2$.

Since $1 \neq -2$, the system has no solution, which means **$L_1$ and $L_2$ do not intersect**.

### 3. Classification and Justification
Because the two lines in $\mathbb{R}^3$ are **neither parallel nor intersecting**, they are **skew lines** (they lie in different, non-intersecting planes).

### Verification
We can verify that $L_1$ and $L_2$ are skew (non-coplanar) by computing the scalar triple product of $\vec{P_1 P_2} = (2 - 1, 0 - 1, 1 - 0) = (1, -1, 1)$ with $v_1$ and $v_2$:
$$\det \begin{pmatrix} 1 & -1 & 1 \\ 1 & 2 & 1 \\ 0 & 1 & -1 \end{pmatrix} = 1(-2 - 1) - (-1)(-1 - 0) + 1(1 - 0) = -3 - 1 + 1 = -3 \neq 0$$
Because the determinant is non-zero, the three vectors do not lie in a common plane, confirming that $L_1$ and $L_2$ are skew.