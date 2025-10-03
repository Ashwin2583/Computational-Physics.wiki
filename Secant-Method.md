## 🧠Concept
The **Secant method** is a root-finding algorithm that (like Newton–Raphson) uses a linear approximation to the function, but it does not require the analytic derivative. Instead, it approximates the derivative by the slope of the line through two most recent approximations. It is therefore often faster than bisection and easier to apply than Newton–Raphson when $f'(x)$ is difficult to compute.

The iteration formula is 

$$x_{n+1}=x_n-f(x_n)\frac{x_{n} - x_{n-1}}{f(x_{n}) - f(x_{n-1})}$$,

which is simply the x-intercept of the secant line through $(x_{n-1},f(x_{n-1}))$ and $(x_{n},f(x_{n}))$.

**Note**: The Secant method is an excellent compromise in practice — it usually converges faster than bisection and avoids derivative evaluation. However, it is less robust than bisection (no guaranteed bracketing) and can fail if two successive function values become equal or nearly equal. Use it when you want derivative-free fast convergence and can supply two reasonable starting guesses.

## 🧮Algorithm for the Bisection method
1. Choose two initial guesses $x_0$ and $x_1$ (ideally close to the root).
2. For n=1, 2,... compute

$$x_{n+1}=x_n-f(x_n)\frac{x_{n} - x_{n-1}}{f(x_{n}) - f(x_{n-1})}$$

3. Stop when $|f(x_{n+1})|<\epsilon$ (or $|x_{n+1} - x_n|<\epsilon), where $\epsilon$ is a chosen tolerance (e.g. $10^{-3}$).
4. If $f(x_n)-f(x_{n+1})=0$ (or extremely small), the method cannot proceed- choose diffrent starting values.

## 🧑‍💻Implementation
The link to the code. This program uses very basic python codes. <br>
➡️ **[Secant Method](https://github.com/Ashwin2583/Computational-Physics/blob/master/Mathematical-Physics/Root-Finding-Algorithm/secant.py)**

## 📊Results
### 📥Inputs
- The defined function is $f(x) = x^{3} - 2x -5$
- Tolerance $\epsilon$ = $10^{-3}$
- The initial guesses<br>
```Enter the first value: 1```
```Enter the second value: 5```
### 📤Output
- ```The value of root is  2.094482421875```