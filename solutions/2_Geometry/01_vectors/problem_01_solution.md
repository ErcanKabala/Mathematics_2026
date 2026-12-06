# Exercise 1. Vector Operations and Their Meaning

## Question
For the vectors $u = (2, -1, 3)$ and $v = (-1, 4, 2)$ in $\mathbb{R}^3$, we need to compute:
$$u + v, \qquad u - v, \qquad 3u - 2v$$
Then, we must verify that $(u + v) - v = u$ and explain geometrically what adding two vectors means.

## Solution

### 1. Computing the Vector Operations
Using component-wise vector addition and scalar multiplication in $\mathbb{R}^3$:

* **Sum $u + v$:**
  $$u + v = (2 + (-1), \; -1 + 4, \; 3 + 2) = (1, 3, 5)$$

* **Difference $u - v$:**
  $$u - v = (2 - (-1), \; -1 - 4, \; 3 - 2) = (3, -5, 1)$$

* **Linear combination $3u - 2v$:**
  $$3u = 3(2, -1, 3) = (6, -3, 9), \qquad 2v = 2(-1, 4, 2) = (-2, 8, 4)$$
  $$3u - 2v = (6 - (-2), \; -3 - 8, \; 9 - 4) = (8, -11, 5)$$

### 2. Geometric Meaning of Adding Two Vectors
Geometrically, vectors represent directed displacements in space. Adding $u + v$ corresponds to the **head-to-tail (triangle) rule** or the **parallelogram rule**: if you place the initial point (tail) of $v$ at the terminal point (head) of $u$, the sum $u + v$ is the single net displacement vector running directly from the tail of $u$ to the head of $v$ (equivalently, the main diagonal of the parallelogram spanned by $u$ and $v$). Subtracting $v$ reverses the second displacement, returning to the endpoint of $u$.

### Verification
We verify the identity $(u + v) - v = u$ by subtracting $v = (-1, 4, 2)$ from our computed sum $u + v = (1, 3, 5)$:
$$(u + v) - v = (1 - (-1), \; 3 - 4, \; 5 - 2) = (2, -1, 3) = u$$
This confirms the arithmetic and illustrates that vector subtraction is the inverse operation of vector addition.