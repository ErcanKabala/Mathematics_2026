# Exercise 5. Angle Between Vectors

## Question
Given the two vectors $u = (1, 1, 0)$ and $v = (1, 0, 1)$ in $\mathbb{R}^3$, we need to:
1. Use the sign of $u \cdot v$ to predict the type of angle between them.
2. Compute the exact angle $\theta$.
3. Compare the computed angle with our qualitative prediction.

## Solution

### 1. Predicting the Type of Angle from the Sign of $u \cdot v$
First, we compute the dot product $u \cdot v$:
$$u \cdot v = (1)(1) + (1)(0) + (0)(1) = 1 + 0 + 0 = 1$$

Because $u \cdot v = \|u\|\|v\|\cos\theta$ and the norms $\|u\|, \|v\|$ are strictly positive, the sign of $u \cdot v$ matches the sign of $\cos\theta$. Since $u \cdot v = 1 > 0$ (and $u, v$ are not scalar multiples of one another), we have $0 < \cos\theta < 1$, which predicts an **acute angle** ($0^\circ < \theta < 90^\circ$).

### 2. Computing the Exact Angle
We compute the Euclidean lengths of $u$ and $v$:
$$\|u\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}, \qquad \|v\| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2}$$

Substituting into the cosine angle formula $\cos\theta = \dfrac{u \cdot v}{\|u\|\|v\|}$:
$$\cos\theta = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2}$$
Taking the inverse cosine on $[0, \pi]$ gives:
$$\theta = \arccos\left(\frac{1}{2}\right) = \frac{\pi}{3}\text{ rad} \quad (\text{or } 60^\circ)$$

### 3. Comparison with the Prediction
The computed angle $\theta = 60^\circ$ ($\frac{\pi}{3}$ radians) lies strictly between $0^\circ$ and $90^\circ$, confirming our initial prediction that the angle between $u$ and $v$ is acute.

### Verification
We can verify this geometrically using the Law of Cosines on the triangle formed by the origin $O = (0, 0, 0)$ and the endpoints $U = (1, 1, 0)$, $V = (1, 0, 1)$: the side lengths are $\|u\| = \sqrt{2}$, $\|v\| = \sqrt{2}$, and $\|u - v\| = \|(0, 1, -1)\| = \sqrt{2}$. Since all three sides equal $\sqrt{2}$, the triangle is equilateral, so every interior angle is $60^\circ$.