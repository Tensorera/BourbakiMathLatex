## 题面

用习题 6 的记号，试证：若令 $x_{i} = a_{i} / \mathrm{A}_{n}$ ，则关系式 $\mathrm{G}_n \geqslant (1 - \alpha)\mathrm{A}_n$ （对 $0 \leqslant \alpha < 1$ ）蕴含：对 $1 \leqslant i \leqslant n$ ，

$$
x _ {i} \left(1 - \frac {x _ {i} - 1}{n - 1}\right) ^ {n - 1} \geqslant (1 - \alpha) ^ {n}.
$$

推出：对每个指标 $i$ ，有 $1 + x' \leqslant x_i \leqslant 1 + x''$ ，其中 $x'$ 是方程的 $\leqslant 0$ 的根，$x''$ 是方程的 $\geqslant 0$ 的根，这里方程指 $(1 + x)e^{-x} = (1 - \alpha)^n$ （cf.~III, p.~115, exerc. 2）。

## 解答

设 $n\ge2$，则 $\sum_jx_j=n$。固定 $i$，其余 $n-1$ 个数的算术平均为 $(n-x_i)/(n-1)$。因此
$$
(1-\alpha)^n\le\prod_jx_j
\le x_i\left(1-\frac{x_i-1}{n-1}\right)^{n-1}
\le x_i e^{-(x_i-1)},
$$
最后一步来自 $\log(1+t)\le t$。函数 $u\mapsto(1+u)e^{-u}$ 在 $[-1,0]$ 上从 $0$ 严格增到 $1$，在 $[0,\infty)$ 上从 $1$ 严格减向 $0$，所以其不小于 $(1-\alpha)^n$ 的区间恰为 $[x',x'']$。代入 $u=x_i-1$ 即得。$n=1$ 时第一式的分式无定义，根给出的结论仍成立，因为 $x_1=1$。

---
