# Exercise 2. Distance as the Length of a Vector

## Question
Given the two points $A = (1, 2, 3)$ and $B = (4, -2, 6)$ in $\mathbb{R}^3$, we need to:
1. Construct the displacement vector $\vec{AB}$.
2. Compute its length $\|\vec{AB}\|$.
3. Compute the distance between $A$ and $B$ using the Cartesian coordinate formula.
4. Explain why both calculations give the exact same result.

## Solution

### 1. Constructing $\vec{AB}$
Subtracting the coordinates of the initial point $A$ from the terminal point $B$ gives:
$$\vec{AB} = B - A = (4 - 1, \; -2 - 2, \; 6 - 3) = (3, -4, 3)$$

### 2. Computing the Length of $\vec{AB}$
Using the Euclidean norm formula $\|v\| = \sqrt{v_1^2 + v_2^2 + v_3^2}$:
$$\|\vec{AB}\| = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}$$

### 3. Computing Distance via the Coordinate Formula
Applying the three-dimensional Euclidean distance formula between $A = (x_A, y_A, z_A)$ and $B = (x_B, y_B, z_B)$:
$$d(A, B) = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$$
$$d(A, B) = \sqrt{(4 - 1)^2 + (-2 - 2)^2 + (6 - 3)^2} = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}$$

### 4. Why Both Calculations Give the Same Result
By definition, the components of the displacement vector $\vec{AB}$ are precisely the coordinate differences $(x_B - x_A, y_B - y_A, z_B - z_A)$. When we apply the Pythagorean theorem in three dimensions to measure the length of $\vec{AB}$, we square and sum those exact same differences before taking the square root. Therefore, the point-to-point distance $d(A, B)$ is simply the geometric length $\|\vec{AB}\|$ of the vector joining $A$ to $B$.

### Verification
Computing the reverse displacement vector $\vec{BA} = A - B = (-3, 4, -3)$ yields $\|\vec{BA}\| = \sqrt{(-3)^2 + 4^2 + (-3)^2} = \sqrt{34}$, confirming symmetry of distance ($d(A, B) = d(B, A)$) and our arithmetic.