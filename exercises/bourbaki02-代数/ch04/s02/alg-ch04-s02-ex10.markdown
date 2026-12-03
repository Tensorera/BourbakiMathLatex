## 题面

设 $f$ 为 $\mathbf{Z}[\mathbf{X}_1, \ldots, \mathbf{X}_n]$ 的一个非零元素。设 $\mathrm{N}(q)$ 为 $f$ 在胞腔 $|x_1| \leqslant q, \ldots, |x_n| \leqslant q$ 中的零点个数。则 $\mathrm{N}(q) / q^n$ 当 $q \to +\infty$ 时趋于 0 。

## 解答

这里数的是胞腔中的整数点。事实上可证 $N(q)=O(q^{n-1})$，其中常数可依赖于 $f$。对 $n=1$，这是非零一元多项式的根数界。设 $n>1$，把 $f$ 视为关于 $X_n$ 的 $d$ 次多项式，首系数 $c\in\mathbf Z[X_1,\ldots,X_{n-1}]$ 非零。对满足 $c(x_1,\ldots,x_{n-1})\ne0$ 的整数点，最后一坐标至多有 $d$ 种使 $f$ 消失，故这一类贡献至多 $d(2\lfloor q\rfloor+1)^{n-1}$。由归纳，满足 $c=0$ 的前 $n-1$ 维整数点有 $O(q^{n-2})$ 个。最后一坐标每点最多有 $2\lfloor q\rfloor+1$ 种，即此类也只贡献 $O(q^{n-1})$。于是 $N(q)/q^n=O(1/q)\to0$。

---
