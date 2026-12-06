# Exercise 15. Comparing Directions Using the Cosine of the Angle

## Question
Given the three vectors in $\mathbb{R}^3$:
$$a = (1, 2, 1), \qquad b = (2, 4, 2), \qquad c = (2, 0, 3)$$
we need to compute $\cos\theta = \dfrac{u \cdot v}{\|u\|\|v\|}$ for each pair of vectors, order the pairs by increasing angle between the vectors, and explain why the value for $a$ and $b$ is $1$ even though the vectors have different lengths.

## Solution

### 1. Computing $\dfrac{u \cdot v}{\|u\|\|v\|}$ for Each Pair
First, we compute the Euclidean norms of the three vectors:
$$\|a\| = \sqrt{1^2 + 2^2 + 1^2} = \sqrt{1 + 4 + 1} = \sqrt{6}$$
$$\|b\| = \sqrt{2^2 + 4^2 + 2^2} = \sqrt{4 + 16 + 4} = \sqrt{24} = 2\sqrt{6}$$
$$\|c\| = \sqrt{2^2 + 0^2 + 3^2} = \sqrt{4 + 0 + 9} = \sqrt{13}$$

Now we compute the dot product and cosine for each of the three pairs:

* **Pair $(a, b)$:**
  $$a \cdot b = (1)(2) + (2)(4) + (1)(2) = 2 + 8 + 2 = 12$$
  $$\cos\theta_{ab} = \frac{a \cdot b}{\|a\|\|b\|} = \frac{12}{\sqrt{6} \cdot 2\sqrt{6}} = \frac{12}{12} = 1$$

* **Pair $(a, c)$:**
  $$a \cdot c = (1)(2) + (2)(0) + (1)(3) = 2 + 0 + 3 = 5$$
  $$\cos\theta_{ac} = \frac{a \cdot c}{\|a\|\|c\|} = \frac{5}{\sqrt{6}\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661$$

* **Pair $(b, c)$:**
  $$b \cdot c = (2)(2) + (4)(0) + (2)(3) = 4 + 0 + 6 = 10$$
  $$\cos\theta_{bc} = \frac{b \cdot c}{\|b\|\|c\|} = \frac{10}{2\sqrt{6}\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661$$

### 2. Ordering the Pairs by Increasing Angle
Because $\cos\theta$ is strictly decreasing for angles $\theta \in [0, \pi]$, larger cosine values correspond to smaller angles:
$$\cos\theta_{ab} = 1 \; > \; \cos\theta_{ac} = \cos\theta_{bc} = \frac{5}{\sqrt{78}}$$
Therefore, the angles satisfy:
$$\theta_{ab} = 0^\circ \; < \; \theta_{ac} = \theta_{bc} = \arccos\!\left(\frac{5}{\sqrt{78}}\right) \approx 55.5^\circ$$
Ordered by **increasing angle**, the pairs are: **$(a, b)$ first (smallest angle, $0^\circ$), followed by the tied pairs $(a, c)$ and $(b, c)$ (equal angles $\approx 55.5^\circ$)**.

### 3. Why $\dfrac{a \cdot b}{\|a\|\|b\|} = 1$ Despite Different Lengths
Observe that $b = (2, 4, 2) = 2(1, 2, 1) = 2a$ is a positive scalar multiple of $a$. While $b$ is twice as long as $a$ ($\|b\| = 2\|a\|$), both vectors point in the **exact same direction and orientation**, so the angle between them is $\theta_{ab} = 0^\circ$ ($\cos 0^\circ = 1$). Algebraically, the formula divides each vector by its own length:
$$\frac{a \cdot b}{\|a\|\|b\|} = \frac{a}{\|a\|} \cdot \frac{b}{\|b\|}$$
Normalizing both $a$ and $b$ reduces both to the identical unit vector $\frac{1}{\sqrt{6}}(1, 2, 1)$, completely canceling out their length difference so that the result depends solely on direction.

### Verification
Using the linearity of the dot product and homogeneity of the norm, since $b = 2a$ with $2 > 0$:
$$\frac{b \cdot c}{\|b\|\|c\|} = \frac{(2a) \cdot c}{(2\|a\|)\|c\|} = \frac{2(a \cdot c)}{2\|a\|\|c\|} = \frac{a \cdot c}{\|a\|\|c\|}$$
This confirms why $(a, c)$ and $(b, c)$ must yield the exact same cosine and angle.