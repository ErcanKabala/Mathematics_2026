# Exercise 10. Continuity of a Piecewise Function

## Question
We need to find the value of the constant $a$ so that the piecewise function:
$$f(x) = \begin{cases} ax + 1, & x < 2, \\ x^2 - 1, & x \ge 2 \end{cases}$$
is continuous at $x = 2$, explicitly comparing the left-hand limit, right-hand limit, and function value.

## Solution

### 1. Computing the Three Quantities at $x = 2$
1. **Left-hand limit ($x \to 2^-$):** For $x < 2$, $f(x)$ is given by the polynomial $ax + 1$, so:
   $$\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} (ax + 1) = 2a + 1$$

2. **Right-hand limit ($x \to 2^+$):** For $x > 2$, $f(x)$ is given by the polynomial $x^2 - 1$, so:
   $$\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 3$$

3. **Function value at $x = 2$:** Since $x = 2$ satisfies $x \ge 2$, we use the second branch:
   $$f(2) = 2^2 - 1 = 3$$

### 2. Comparing the Three Quantities and Solving for $a$
By definition, $f$ is continuous at $x = 2$ if and only if all three quantities agree:
$$\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2)$$

Notice that the right-hand limit and the function value already agree ($\lim_{x \to 2^+} f(x) = f(2) = 3$). Equating the left-hand limit to this common value gives:
$$2a + 1 = 3 \implies 2a = 2 \implies a = 1$$

### Verification
With $a = 1$, the left branch becomes $x + 1$. Checking all three values at $x = 2$:
* $\lim_{x \to 2^-} (x + 1) = 2 + 1 = 3$,
* $\lim_{x \to 2^+} (x^2 - 1) = 4 - 1 = 3$,
* $f(2) = 4 - 1 = 3$.
  All three quantities equal $3$, confirming continuity at $x = 2$.