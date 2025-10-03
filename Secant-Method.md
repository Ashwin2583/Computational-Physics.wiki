## 🧠Concept
The **Secant method** is a root-finding algorithm that (like Newton–Raphson) uses a linear approximation to the function, but it does not require the analytic derivative. Instead, it approximates the derivative by the slope of the line through two most recent approximations. It is therefore often faster than bisection and easier to apply than Newton–Raphson when $f'(x)$ is difficult to compute.

The iteration formula is 

$$x_{n+1}=x_n-f(x_n)\frac{x_{n} - x_{n-1}}{f(x_{n}) - f(x_{n-1})}$$,

which is simply the x-intercept of the secant line through $(x_{n-1},f(x_{n-1}))$ and $(x_{n},f(x_{n}))$.

**Note**: The Secant method is an excellent compromise in practice — it usually converges faster than bisection and avoids derivative evaluation. However, it is less robust than bisection (no guaranteed bracketing) and can fail if two successive function values become equal or nearly equal. Use it when you want derivative-free fast convergence and can supply two reasonable starting guesses.
