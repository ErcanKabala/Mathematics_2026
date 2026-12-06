# Exercise 10. Triangle Area from Vectors

## Question
The points $A = (0, 0, 0)$, $B = (2, 1, 0)$, and $C = (1, 3, 2)$ in $\mathbb{R}^3$ form a triangle. We need to construct $\vec{AB}$ and $\vec{AC}$, compute the area of the parallelogram spanned by them using the cross product, find the area of $\triangle ABC$, and explain the geometric factor $\frac{1}{2}$.

## Solution

### 1. Constructing $\vec{AB}$ and $\vec{AC}$
Taking $A = (0, 0, 0)$ as the common vertex:
$$\vec{AB} = B - A = (2 - 0, \; 1 - 0, \; 0 - 0) = (2, 1, 0)$$
$$\vec{AC} = C - A = (1 - 0, \; 3 - 0, \; 2 - 0) = (1, 3, 2)$$

### 2. Computing the Area of the Parallelogram
First, we compute the cross product $\vec{AB} \times \vec{AC}$:
$$\vec{AB} \times \vec{AC} = \begin{vmatrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 2 & 1 & 0 \\ 1 & 3 & 2 \end{vmatrix} = \big((1)(2) - (0)(3)\big)\mathbf{i} - \big((2)(2) - (0)(1)\big)\mathbf{j} + \big((2)(3) - (1)(1)\big)\mathbf{k}$$
$$\vec{AB} \times \vec{AC} = (2, -4, 5)$$

The area of the parallelogram spanned by $\vec{AB}$ and $\vec{AC}$ equals the Euclidean length of their cross product:
$$\text{Area}_{\text{parallelogram}} = \|\vec{AB} \times \vec{AC}\| = \sqrt{2^2 + (-4)^2 + 5^2} = \sqrt{4 + 16 + 25} = \sqrt{45} = 3\sqrt{5}$$

### 3. Finding the Area of $\triangle ABC$
Taking half of the parallelogram area gives:
$$\text{Area}_{\triangle ABC} = \frac{1}{2} \|\vec{AB} \times \vec{AC}\| = \frac{\sqrt{45}}{2} = \frac{3\sqrt{5}}{2}$$

### 4. Explaining the Factor $\frac{1}{2}$
The two adjacent edge vectors $\vec{AB}$ and $\vec{AC}$ span a full parallelogram whose fourth vertex is $D = A + \vec{AB} + \vec{AC} = (3, 4, 2)$. The diagonal segment $BC$ cuts this parallelogram into two congruent triangles ($\triangle ABC$ and $\triangle DCB$) of equal area. Consequently, the area of $\triangle ABC$ is exactly $\frac{1}{2}$ of the area of the full parallelogram.

### Verification
We can verify the triangle area independently using the dot product formula $\text{Area}_{\triangle ABC} = \frac{1}{2}\sqrt{\|\vec{AB}\|^2 \|\vec{AC}\|^2 - (\vec{AB} \cdot \vec{AC})^2}$:
* $\|\vec{AB}\|^2 = 2^2 + 1^2 + 0^2 = 5$, $\|\vec{AC}\|^2 = 1^2 + 3^2 + 2^2 = 14$, and $\vec{AB} \cdot \vec{AC} = (2)(1) + (1)(3) + (0)(2) = 5$.
* $\frac{1}{2}\sqrt{(5)(14) - 5^2} = \frac{1}{2}\sqrt{70 - 25} = \frac{\sqrt{45}}{2} = \frac{3\sqrt{5}}{2}$, confirming our result.