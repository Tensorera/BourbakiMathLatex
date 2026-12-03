## 题面

¶ $a)$ 设 $\mathbf{f}$ 是定义在有限区间 $\mathrm{I} = [-a, + a]$ 上且连续的向量函数，取值于赋范空间 $\mathrm{E}$（在 $\mathbf{R}$ 上）中，并且在 $\mathrm{I}$ 上两次可导。若令 $\mathrm{M}_0 = \sup_{x\in \mathrm{I}}\| \mathbf{f}(x)\|$、$\mathrm{M}_2 = \sup_{x\in \mathrm{I}}\| \mathbf{f}''(x)\|$，证明对一切 $x\in \mathrm{I}$ 有

$$
\left\| \mathbf {f} ^ {\prime} (x) \right\| \leqslant \frac {\mathrm{M} _ {0}}{a} + \frac {x ^ {2} + a ^ {2}}{2 a} \mathrm{M} _ {2}
$$

（把诸差 $\mathbf{f}(a) - \mathbf{f}(x)$、$\mathbf{f}(-a) - \mathbf{f}(x)$ 表出）。

b) 由 a) 推出：若 f 是区间 I（有界或否）上的两次可导函数，并且 $\mathbf{M}_{0} = \sup_{x \in I} \| \mathbf{f}(x) \|$ 与 $\mathbf{M}_{2} = \sup_{x \in I} \| \mathbf{f}''(x) \|$ 有限，则 $\mathbf{M}_{1} = \sup_{x \in I} \| \mathbf{f}'(x) \|$ 也有限，并且有：

$$
\mathrm{M} _ {1} \leqslant 2 \sqrt {\mathrm{M} _ {0} \mathrm{M} _ {2}} \quad \text { if   I   has   length } \geqslant 2 \sqrt {\frac {M _ {0}}{\mathrm{M} _ {2}}}
$$

$$
\mathrm{M} _ {1} \leqslant \sqrt {2} \sqrt {\mathrm{M} _ {0} \mathrm{M} _ {2}} \quad \text { if } \mathrm{I} = \mathbf {R}.
$$

证明在这两个不等式中，数 2 与 $\sqrt{2}$ 分别不能换成更小的数（先考虑仅设 f 具有二阶右导数的情形，并证明此时取 f 为“分段”等于二次多项式的实函数，前述不等式中的两项可以变成相等的）。

c) 由 $b)$ 推出：若 $\mathbf{f}$ 是 $p$ 次可导的（在 $\mathbf{R}$ 上），并且 $\mathbf{M}_p = \sup_{x \in \mathbf{R}} \| \mathbf{f}^{(p)}(x) \|$

与 $M_{0}=\sup_{x\in\mathbf{R}}\|\mathbf{f}(x)\|$ 有限，则数 $M_{k}=\sup_{x\in\mathbf{R}}\left\|\mathbf{f}^{(k)}(x)\right\|$ 中的每一个都有限（因为

$1 \leqslant k \leqslant p - 1)$ 以及

$$
\mathbf {M} _ {k} \leqslant 2 ^ {k (p - k) / 2} \mathbf {M} _ {0} ^ {1 - k / p} \mathbf {M} _ {p} ^ {k / p}.
$$

## 解答

---
