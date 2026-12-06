# Exercise 3. Vector Normalization

## Question
For the vector $v = (3, 4)$ in $\mathbb{R}^2$, we need to:
1. Find a unit vector $e$ with the same direction and orientation as $v$.
2. Check that $\|e\| = 1$.
3. Reconstruct $v$ in the form $v = \|v\|e$.
4. Explain what changes during normalization and what remains unchanged.

## Solution

### 1. Finding the Unit Vector $e$
First, we compute the Euclidean length (norm) of $v = (3, 4)$:
$$\|v\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5$$

Dividing $v$ by its positive length $\|v\| = 5$ produces the unit vector $e$:
$$e = \frac{v}{\|v\|} = \frac{1}{5}(3, 4) = \left(\frac{3}{5}, \; \frac{4}{5}\right)$$

### 2. Checking That $\|e\| = 1$
We compute the norm of $e = \left(\frac{3}{5}, \frac{4}{5}\right)$:
$$\|e\| = \sqrt{\left(\frac{3}{5}\right)^2 + \left(\frac{4}{5}\right)^2} = \sqrt{\frac{9}{25} + \frac{16}{25}} = \sqrt{\frac{25}{25}} = \sqrt{1} = 1$$

### 3. Reconstructing $v$ in the Form $v = \|v\|e$
Multiplying the unit vector $e$ by the scalar length $\|v\| = 5$:
$$\|v\|e = 5\left(\frac{3}{5}, \; \frac{4}{5}\right) = \left(5 \cdot \frac{3}{5}, \; 5 \cdot \frac{4}{5}\right) = (3, 4) = v$$

### 4. What Changes and What Remains Unchanged
* **What changes:** Only the **magnitude (length)** of the vector changes, scaling down from $\|v\| = 5$ to $\|e\| = 1$.
* **What remains unchanged:** Both the **direction (line of action)** and the **orientation (sense)** remain completely unchanged. Because we multiply $v$ by a strictly positive scalar $\frac{1}{\|v\|} = \frac{1}{5} > 0$, the vector is neither rotated nor reversed; it continues to point along the exact same ray from the origin.

### Verification
The ratio of the $y$-component to the $x$-component before normalization is $\frac{4}{3}$, and after normalization it is $\frac{4/5}{3/5} = \frac{4}{3}$ with both components remaining positive, confirming identical direction and orientation alongside $\|e\| = 1$.