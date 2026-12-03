## 题面

¶ a) 设 $f$ 是 $\mathbf{R}$ 上的两次可导实函数，使得 $(f(x))^2 \leqslant a$ 与 $(f'(x))^2 + (f''(x))^2 \leqslant b$ 在 $\mathbf{R}$ 上成立；证明

$$
(f (x)) ^ {2} + \left(f ^ {\prime} (x)\right) ^ {2} \leqslant \max (a, b)
$$

在 R 上成立（用反证法论证，注意若函数 $f^{2}+f^{\prime2}$ 取值 $c > \max(a, b)$（在某点 $x_{0}$ 处），则存在两点 $x_{1}, x_{2}$，使得 $x_{1} < x_{0} < x_{2}$，并且在 $x_{1}$ 与 $x_{2}$ 处函数 $f^{\prime}$ 取的值足够小，使 $f^{2} + f^{\prime2}$ 取值 < c；然后考虑 $[x_{1}, x_{2}]$ 中使 $f^{2} + f^{\prime2}$ 在该区间上达到其上确界的一点）。

b) 设 $f$ 是 $n$ 次可导的实函数，定义在 $\mathbf{R}$ 上，使得 $(f(x))^2 \leqslant a$ 与 $(f^{(n - 1)}(x))^2 + (f^{(n)}(x))^2 \leqslant b$ 在 $\mathbf{R}$ 上成立；证明这时

$$
(f ^ {(k - 1} (x)) ^ {2} + (f ^ {(k)} (x)) ^ {2} \leqslant \max (a, b)
$$

在 $\mathbf{R}$ 上对 $1 \leqslant k \leqslant n$ 成立。（对 $n$ 作归纳论证；注意，依习题 12，上确界 $c$（$(f'(x))^2$ 在 $\mathbf{R}$ 上的）是有限的；通过归结为矛盾来证明必有 $c \leqslant \max(a, b)$：假设 $c > \max(a, b)$，选取常数 $\lambda$ 与 $\mu$，使得对函数 $g = \lambda f + \mu$ 有 $|g(x)| \leqslant 1$、$|g'(x)| \leqslant 1$，然而 $(g(x))^2 + (g'(x))^2 \leqslant 1$ 不可能对一切 $x$ 都成立。

## 解答

---
