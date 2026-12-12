## 题面

设 $\mathbf{f}$ 是 $n$ 次可导的向量函数，定义在区间 $\mathrm{I} \subset \mathbf{R}$ 上。证明对 $1 / x \in \mathrm{I}$ 恒有

$$
\frac {1}{x ^ {n + 1}} \mathbf {f} ^ {(n)} \left(\frac {1}{x}\right) = (- 1) ^ {n} \mathrm{D} ^ {n} \left(x ^ {n - 1} \mathbf {f} \left(\frac {1}{x}\right)\right)
$$

（对 $n$ 作归纳论证）。

## 解答

对 $n=0$ 成立。令 $u_n(x)=x^{n-1}f(1/x)$，则 $u_{n+1}=xu_n$。Leibniz 公式给出 $D^{n+1}u_{n+1}=(xD+n+1)D^n u_n$。把归纳假设 $D^n u_n=(-1)^n x^{-n-1} f^{(n)}(1/x)$ 代入，幂函数求导产生的项被 $n+1$ 项抵消，只余
$$
(-1)^{n+1}x^{-n-2}f^{(n+1)}(1/x).
$$
这就是下一阶公式。

---
