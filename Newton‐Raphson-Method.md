## 🧠Concept
The **Newton–Raphson method** (also called the tangent method) is an iterative root-finding technique that uses the idea of successive linear approximations. Unlike the bisection method, which only relies on interval halving, Newton–Raphson makes use of both the function value and its derivative to converge faster to the root. <br>
The iteration formula is:

$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$$

This method generally converges faster than bisection if the initial guess is close to the actual root. 
![newton_raphson](https://github.com/user-attachments/assets/c55ff69e-0113-4928-a86d-5a21c413944f)
However, it may fail to converge if the derivative becomes zero or if the guess is poor.

## 🧮Algorithm for the Bisection method
1. Choose an initial guess $x_0$ close to the suspected root.
2. Compute the next approximation using

$$x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$$

3. Check convergence: if $|(f(x_{n+1}))|<\epsilon$, stop the iteration.
4. Otherwise, repeat step 2 until the required accuracy is achieved.

*Note:* Commonly used tolerance is $\epsilon=10^{-3}$ or smaller depending on precision needs.

## 🧑‍💻Implementation
The link to the code. This program uses very basic python codes. <br>
➡️ **[Newton-Raphson Method](https://github.com/Ashwin2583/Computational-Physics/blob/master/Mathematical-Physics/Root-Finding-Algorithm/newton.py)**

## 📊Results
### 📥Inputs
- The defined function is $f(x) = x^{3} - 2x -5$
- The initial guesses<br>
```Enter Guess: 2```
### 📤Output
- ```The value of root is  2.094482421875```