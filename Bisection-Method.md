## 🧠Concept
One of the first numerical methods developed to find the root of a nonlinear equation $f(x) = 0$ was the bisection method (also called the binary search method). This method is also called the interval halving method, the binary search method or the dichotomy method. The method is based on the **[Intermediate Value Theorem](https://www.geeksforgeeks.org/maths/intermediate-value-theorem/)**, which states that is $f(x)$ is a continuous function on the interval $[a,b]$ and $f(a)$ and $f(b)$ have opposite signs, then there is at least one root of the equation $f(x) = 0$ in the interval $(a,b)$.

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/66e2da54-bb10-4179-b801-c7a7d86ec8f5" />

## 🧮Algorithm for the Bisection method
1. Choose a and b as two guesses such that $f(a)*f(b) < 0$ (or $f(x)$ changes sign between a and b).
2. Estimate the root c of the equation $f(x) = 0$ as the midpoint between a & b as

 $$c = \frac{a + b}{2}$$

3. If $f(a)*f(c) < 0$, then the root lies between a and c; then a = a and b = c.
4. If $f(a)*f(c) > 0$, then the root lies between c and b; then a = c and b = b.
5. If $f(c) = 0$; then the root is c. Stop the algorithm if this is true.

Note: In order to check step 5 correctly compare the absolute function value of the root with a pre-specified tolerance preferably $\epsilon = 10^{-3}$.

## 🧑‍💻Implementation
The link to the code. This program uses very basic python codes. <br>
➡️ **[Bisection Method](https://github.com/Ashwin2583/Computational-Physics/blob/master/Mathematical-Physics/Root-Finding-Algorithm/bisection.py)**

## 📊Results
### 📥Inputs
- The defined function is $f(x) = x^{3} - 2x -5$
- The initial guesses<br>
```Enter a: 1``` <br>
```Enter b: 5```
### 📤Output
- ```The value of root is  2.094482421875```