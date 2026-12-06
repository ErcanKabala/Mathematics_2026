# Exercise 4. Dot Product and Perpendicularity

## Question
For the vectors $u = (1, 2, -1)$ and $v = (2, -1, 3)$ in $\mathbb{R}^3$, we need to compute $u \cdot v$ and determine whether the vectors are perpendicular. Then, we must find the value of $a$ so that $w = (2, -1, a)$ is perpendicular to $u$, and check the result.

## Solution

### 1. Computing $u \cdot v$ and Testing Perpendicularity
Using the dot product formula $u \cdot v = u_1 v_1 + u_2 v_2 + u_3 v_3$:
$$u \cdot v = (1)(2) + (2)(-1) + (-1)(3) = 2 - 2 - 3 = -3$$

Two non-zero vectors are perpendicular (orthogonal) if and only if their dot product equals $0$. Since $u \cdot v = -3 \neq 0$, **$u$ and $v$ are not perpendicular** (the negative dot product indicates an obtuse angle between them).

### 2. Finding $a$ So That $w = (2, -1, a)$ Is Perpendicular to $u$
To make $w \perp u$, we impose the orthogonality condition $u \cdot w = 0$:
$$u \cdot w = (1)(2) + (2)(-1) + (-1)(a) = 0$$
$$2 - 2 - a = 0 \implies -a = 0 \implies a = 0$$

Thus, the required vector is **$w = (2, -1, 0)$**.

### Verification
We verify the orthogonality of $u = (1, 2, -1)$ and $w = (2, -1, 0)$ by computing their dot product directly:
$$u \cdot w = (1)(2) + (2)(-1) + (-1)(0) = 2 - 2 + 0 = 0$$
Since the dot product is $0$, $w$ is indeed perpendicular to $u$.