# Exercise 2. A Line in Space

## Question
Given the parametric equation of a line $L$ in $\mathbb{R}^3$:
$$L : (x, y, z) = (2, -1, 3) + t(1, 2, -2), \quad t \in \mathbb{R}$$
we need to:
1. State a point on the line and its direction vector.
2. Check whether the point $P = (4, 3, -1)$ lies on $L$.
3. Find the point on $L$ corresponding to the parameter value $t = -1$.

## Solution

### 1. Point on the Line and Direction Vector
Comparing $L : (x, y, z) = (2, -1, 3) + t(1, 2, -2)$ with the standard vector-parametric form $P_0 + tv$:
* **A point on the line** (corresponding to $t = 0$) is **$P_0 = (2, -1, 3)$**.
* **The direction vector** of the line is **$v = (1, 2, -2)$**.

### 2. Checking Whether $P = (4, 3, -1)$ Lies on $L$
The point $P = (4, 3, -1)$ lies on $L$ if and only if there exists a single real number $t$ that satisfies all three coordinate equations simultaneously:
$$\begin{cases} 2 + t = 4, \\ -1 + 2t = 3, \\ 3 - 2t = -1. \end{cases}$$

Solving each equation individually for $t$:
* From the $x$-coordinate: $2 + t = 4 \implies t = 2$.
* From the $y$-coordinate: $-1 + 2t = 3 \implies 2t = 4 \implies t = 2$.
* From the $z$-coordinate: $3 - 2t = -1 \implies -2t = -4 \implies t = 2$.

Because all three equations yield the exact same parameter value $t = 2$, **$P = (4, 3, -1)$ lies on $L$**.

### 3. Point Corresponding to $t = -1$
Substituting $t = -1$ into the parametric equation gives:
$$Q = (2, -1, 3) + (-1)(1, 2, -2) = (2 - 1, \; -1 - 2, \; 3 + 2) = (1, -3, 5)$$

### Verification
We verify both points directly:
* Substituting $t = 2$ into $L$: $(2 + 2, \; -1 + 2(2), \; 3 - 2(2)) = (4, 3, -1) = P$.
* Computing the displacement vector from $P_0 = (2, -1, 3)$ to $Q = (1, -3, 5)$ gives $\vec{P_0 Q} = (1 - 2, -3 - (-1), 5 - 3) = (-1, -2, 2) = -v$, confirming that $Q$ lies along the direction of $L$.