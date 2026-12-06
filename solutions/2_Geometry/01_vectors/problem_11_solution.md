# Exercise 11. Decomposition into Parallel and Perpendicular Components

## Question
We need to decompose $u = (3, 4)$ into components $u_{\parallel}$ parallel to $v = (1, 2)$ and $u_{\perp}$ perpendicular to $v$. Then, we must check that:
$$u = u_{\parallel} + u_{\perp} \qquad \text{and} \qquad u_{\perp} \cdot v = 0$$
and explain why these serve as two independent checks of correctness.

## Solution

### 1. Computing $u_{\parallel}$ and $u_{\perp}$
The component of $u$ parallel to $v$ is its orthogonal projection onto $v$:
$$u_{\parallel} = \operatorname{proj}_v u = \frac{u \cdot v}{v \cdot v} v$$

Computing the dot products:
$$u \cdot v = (3)(1) + (4)(2) = 3 + 8 = 11, \qquad v \cdot v = \|v\|^2 = 1^2 + 2^2 = 5$$

Substituting into the formula gives:
$$u_{\parallel} = \frac{11}{5}(1, 2) = \left(\frac{11}{5}, \; \frac{22}{5}\right)$$

The component of $u$ perpendicular to $v$ is obtained by subtracting $u_{\parallel}$ from $u$:
$$u_{\perp} = u - u_{\parallel} = (3, 4) - \left(\frac{11}{5}, \; \frac{22}{5}\right) = \left(\frac{15 - 11}{5}, \; \frac{20 - 22}{5}\right) = \left(\frac{4}{5}, \; -\frac{2}{5}\right)$$

### 2. Checking Both Conditions
* **Additive decomposition check ($u = u_{\parallel} + u_{\perp}$):**
  $$u_{\parallel} + u_{\perp} = \left(\frac{11}{5}, \; \frac{22}{5}\right) + \left(\frac{4}{5}, \; -\frac{2}{5}\right) = \left(\frac{15}{5}, \; \frac{20}{5}\right) = (3, 4) = u$$
* **Orthogonality check ($u_{\perp} \cdot v = 0$):**
  $$u_{\perp} \cdot v = \left(\frac{4}{5}\right)(1) + \left(-\frac{2}{5}\right)(2) = \frac{4}{5} - \frac{4}{5} = 0$$

### 3. Why These Are Two Independent Checks of Correctness
* The condition **$u = u_{\parallel} + u_{\perp}$** checks **completeness (algebraic consistency)**: it guarantees that the two pieces recombine to recover the exact original vector $u$ without any arithmetic error. However, infinitely many pairs of vectors add up to $u$ (for instance, $(3, 0) + (0, 4) = (3, 4)$) without aligning with $v$.
* The condition **$u_{\perp} \cdot v = 0$** (together with $u_{\parallel}$ being a scalar multiple of $v$) checks **geometric orientation**: it guarantees that the decomposition occurs specifically along the orthogonal axes parallel and perpendicular to $v$. Because the orthogonal decomposition of $u$ along $v$ is unique, passing both independent tests proves that $u_{\parallel}$ and $u_{\perp}$ are the exact components.

### Verification
By the Pythagorean theorem for orthogonal vectors, we also verify $\|u_{\parallel}\|^2 + \|u_{\perp}\|^2 = \|u\|^2$:
$$\left(\frac{11^2 + 22^2}{25}\right) + \left(\frac{4^2 + (-2)^2}{25}\right) = \frac{121 + 484 + 16 + 4}{25} = \frac{625}{25} = 25 = 3^2 + 4^2 = \|u\|^2$$