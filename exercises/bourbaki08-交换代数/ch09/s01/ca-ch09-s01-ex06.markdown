## 题面

**第 6 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 A 是一个 $\mathbf{Z}_{(p)}$ -代数。设 n 为整数，$n \geqslant 1$，$\boldsymbol{g} = (g_{0}, \ldots, g_{n-1})$ 是 $\mathrm{W}_{n}(\mathrm{A})$ 的一个元素，且 $f = g_{0}$。若以 $\mathrm{A}_{f}$（相应地，$\mathrm{W}_{n}(\mathrm{A})_{\boldsymbol{g}}$）表示 A（相应地，$\mathrm{W}_{n}(\mathrm{A})$）关于 f 的幂（相应地，g 的幂）所成乘法系的局部化，则有 $\mathrm{W}_{n}(\mathrm{A}_{f}) = \mathrm{W}_{n}(\mathrm{A})_{\boldsymbol{g}}$。

## 解答

一般 $\mathbf Z_{(p)}$-代数的断言按字面不成立。取 $A=\mathbf Q$、$n=2$、$\mathbf g=(1,-1/p)$。鬼映射给 $W_2(\mathbf Q)=\mathbf Q^2$，$\mathbf g$ 的鬼坐标为 $(1,0)$，故沿它的局部化是 $\mathbf Q$，但 $f=1$，$W_2(A_f)=\mathbf Q^2$。

当沿两个元同时局部化时，恒有规范同构
$$
W_n(A)_{\mathbf g,\tau(f)}\simeq W_n(A_f)_{\overline{\mathbf g}}.
$$
事实上，只沿 $\tau(f)$ 局部化就给 $W_n(A_f)$：乘 $\tau(f)^s$ 在第 $i$ 坐标乘 $f^{sp^i}$，比较鬼分量即可证明该公式。因坐标只有有限多个，取足够大的 $s$ 就能同时清分母，也能同时杀掉一个在 $W_n(A_f)$ 中为零的向量的全部坐标。这证明 $W_n(A)_{\tau(f)}\simeq W_n(A_f)$，再倒置 $\mathbf g$ 即得断言。

若额外假定 $A$ 的特征为 $p$，则 $W_n(A)$ 的首坐标核 $V_1$ 幂零（用 $V_iV_j\subset V_{i+j}$）。$\mathbf g$ 与 $\tau(f)$ 在该幂零理想模下相同，所以倒置两者中的一个后另一个自动可逆；同时局部化此时分别等于两边的单个局部化，得题给同构。

---
