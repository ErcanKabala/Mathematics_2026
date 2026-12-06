# Exercise 9. Cross Product as a Perpendicular Direction

## Question
For the vectors $u = (1, 2, 0)$ and $v = (0, 1, 3)$ in $\mathbb{R}^3$, we need to compute $u \times v$, use dot products to check that it is perpendicular to both $u$ and $v$, compute $v \times u$, and compare the two cross products.

## Solution

### 1. Computing $u \times v$
Using the determinant expansion for the cross product in $\mathbb{R}^3$:
$$u \times v = (1, 2, 0) \times (0, 1, 3) = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 2 & 0 \\ 0 & 1 & 3 \end{vmatrix}$$
$$u \times v = \big((2)(3) - (0)(1)\big)\mathbf{i} - \big((1)(3) - (0)(0)\big)\mathbf{j} + \big((1)(1) - (2)(0)\big)\mathbf{k}$$
$$u \times v = (6, -3, 1)$$

### 2. Checking Perpendicularity Using Dot Products
We compute the dot product of $u \times v = (6, -3, 1)$ with both $u$ and $v$:
* $(u \times v) \cdot u = (6)(1) + (-3)(2) + (1)(0) = 6 - 6 + 0 = 0 \implies (u \times v) \perp u$.
* $(u \times v) \cdot v = (6)(0) + (-3)(1) + (1)(3) = 0 - 3 + 3 = 0 \implies (u \times v) \perp v$.

### 3. Computing $v \times u$
Reversing the order of the rows in the determinant:
$$v \times u = (0, 1, 3) \times (1, 2, 0) = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 0 & 1 & 3 \\ 1 & 2 & 0 \end{vmatrix}$$
$$v \times u = \big((1)(0) - (3)(2)\big)\mathbf{i} - \big((0)(0) - (3)(1)\big)\mathbf{j} + \big((0)(2) - (1)(1)\big)\mathbf{k}$$
$$v \times u = (-6, 3, -1)$$

### 4. Comparing $u \times v$ and $v \times u$
Comparing the two results shows that:
$$v \times u = (-6, 3, -1) = -(6, -3, 1) = -(u \times v)$$
Both vectors have the exact same magnitude ($\|u \times v\| = \|v \times u\| = \sqrt{6^2 + (-3)^2 + 1^2} = \sqrt{46}$) and lie along the exact same line perpendicular to the plane spanned by $u$ and $v$, but they point in **opposite orientations** (reflecting the anti-commutative property of the cross product and the right-hand rule).

### Verification
Adding the two cross products gives $(u \times v) + (v \times u) = (6, -3, 1) + (-6, 3, -1) = (0, 0, 0)$, confirming anti-symmetry and our component calculations.