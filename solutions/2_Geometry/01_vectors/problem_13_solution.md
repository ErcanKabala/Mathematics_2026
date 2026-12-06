# Exercise 13. Do Four Points Lie in One Plane?

## Question
Given the four points in $\mathbb{R}^3$:
$$A = (0, 0, 0), \qquad B = (1, 2, 0), \qquad C = (0, 1, 1), \qquad D = (2, 5, 1)$$
we need to:
1. Construct $\vec{AB}$ and $\vec{AC}$.
2. Find the normal vector $n = \vec{AB} \times \vec{AC}$.
3. Construct $\vec{AD}$ and check whether $\vec{AD} \cdot n = 0$.
4. Decide whether $D$ lies in the plane determined by $A, B, C$, and justify the geometric criterion.

## Solution

### 1. Constructing $\vec{AB}$ and $\vec{AC}$
Since $A = (0, 0, 0)$ is the origin:
$$\vec{AB} = B - A = (1, 2, 0), \qquad \vec{AC} = C - A = (0, 1, 1)$$

### 2. Finding $n = \vec{AB} \times \vec{AC}$
Computing the cross product:
$$n = \vec{AB} \times \vec{AC} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 2 & 0 \\ 0 & 1 & 1 \end{vmatrix} = \big((2)(1) - (0)(1)\big)\mathbf{i} - \big((1)(1) - (0)(0)\big)\mathbf{j} + \big((1)(1) - (2)(0)\big)\mathbf{k}$$
$$n = (2, -1, 1)$$

### 3. Constructing $\vec{AD}$ and Checking $\vec{AD} \cdot n = 0$
Constructing $\vec{AD} = D - A = (2, 5, 1)$ and taking the dot product with $n = (2, -1, 1)$:
$$\vec{AD} \cdot n = (2)(2) + (5)(-1) + (1)(1) = 4 - 5 + 1 = 0$$
Thus, **$\vec{AD} \cdot n = 0$ holds**.

### 4. Coplanarity Decision and Criterion Justification
* **Decision:** **Yes**, the point $D$ lies in the plane determined by $A, B, C$ (all four points are coplanar).
* **Justification:** Because $\vec{AB}$ and $\vec{AC}$ are linearly independent ($n \neq 0$), they span a unique plane through $A$, and $n = \vec{AB} \times \vec{AC}$ is perpendicular to every vector in that plane. A fourth point $D$ belongs to this plane if and only if the displacement vector $\vec{AD}$ is orthogonal to the normal vector $n$, meaning the scalar triple product $(\vec{AB} \times \vec{AC}) \cdot \vec{AD} = 0$ (geometrically, the parallelepiped spanned by $\vec{AB}, \vec{AC}, \vec{AD}$ collapses flat with zero volume).

### Verification
Since $\vec{AD}$ lies in the plane spanned by $\vec{AB}$ and $\vec{AC}$, we can explicitly express $\vec{AD}$ as a linear combination of $\vec{AB}$ and $\vec{AC}$:
$$2\vec{AB} + 1\vec{AC} = 2(1, 2, 0) + (0, 1, 1) = (2, 4, 0) + (0, 1, 1) = (2, 5, 1) = \vec{AD}$$
This directly confirms that $D$ lies in the plane of $A, B, C$.