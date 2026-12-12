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

**a)** 向量 Taylor 估计给
$$
f(\pm a)=f(x)+(\pm a-x)f'(x)+R_\pm,\qquad
\|R_\pm\|\le M_2(\pm a-x)^2/2.
$$
相减后由 $\|f(a)-f(-a)\|\le2M_0$，再除以 $2a$，即得所列不等式。

**b)** 对任一点取含它的长度为 $2r$ 的子区间应用 a)，得到统一界 $M_0/r+rM_2$；若端点不属于 $I$ 且长度恰取到总长，可令 $r$ 从小处趋近目标值。因此不论 $I$ 是否有界，选任一正的许可长度已得 $M_1$ 有限。若 $M_0,M_2>0$ 且长度足够，取 $r=\sqrt{M_0/M_2}$，得到第一常数。在全实线可令所考察点为子区间中心，a) 的界改善成 $M_0/r+(r/2)M_2$，取 $r=\sqrt{2M_0/M_2}$，得到第二常数。若 $M_0=0$ 则为零函数；若 $M_2=0$，$f$ 仿射，在全实线上有界便为常数。

第一常数在 $[0,2]$ 上由 $f(x)=1-(2-x)^2/2$ 取得，此时 $M_0=M_2=1$、$M_1=2$。对全实线令 $s=\sqrt2$，在 $[0,s]$ 上置 $f(t)=-1+t^2/2$，在 $[s,2s]$ 上置 $f(t)=1-(2s-t)^2/2$，再关于 $2s$ 反射并以 $4s$ 为周期延拓。它是 $C^1$，$|f|\le1$，$f'$ 为 Lipschitz 常数 $1$ 的函数且最大模为 $\sqrt2$。与支撑缩至零的非负光滑积分一核卷积，可得光滑函数，仍满足 $M_0,M_2\le1$（卷积后的 $f'$ 仍为 $1$-Lipschitz），且 $M_1$ 趋于 $\sqrt2$。故第二常数也不能减小。

**c)** 先证明中间阶有界。把 $f(x+j)$ 对 $x$ 作 $p-1$ 阶 Taylor 展开（$j=0,\ldots,p-1$），余项范数由 $M_p j^p/p!$ 一致控制。Vandermonde 矩阵可逆，故各 $f^{(k)}(x)$ 由这些值和余项的固定线性组合表示，从而有界。若某阶上确界为零，则 $f$ 是有界多项式而恒定，结论直接。其余情形对 $f^{(k-1)}$ 用 b) 的全实线估计，令 $A_k=\log M_k$，有
$$
2A_k\le A_{k-1}+A_{k+1}+\log2.
$$
令 $B_k=A_k-\tfrac12k(p-k)\log2$，则 $2B_k\le B_{k-1}+B_{k+1}$，故 $B_k$ 不超过两端点的线性插值（相邻差分不减）。指数化得到所列公式。

---
