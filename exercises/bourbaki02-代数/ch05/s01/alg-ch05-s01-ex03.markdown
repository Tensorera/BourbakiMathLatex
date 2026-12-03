## 题面

设 $\mathbf{A}$ 为一个交换环。对于每个多项式 $f \in \mathbf{A}[\mathbf{X}]$ ，我们在多项式环 $\mathbf{A}[\mathbf{X}, \mathbf{Y}]$ （$\mathbf{A}$ 上的两个未定元的多项式环）中写下

$$
f (\mathbf {X} + \mathbf {Y}) = \sum_ {m = 0} ^ {\infty} \Delta_ {m} f (\mathbf {X}) \mathbf {Y} ^ {m},
$$

其中 $\Delta_{m}$ 因而是 A[X] 到自身的一个 A-线性映射。

a) 若 Z 是一个未定元，且 $\tau_{Z}$ 是 A[X] 到 A[X, Z] 的一个 A-线性映射，满足 $\tau_{Z}f = f(X + Z)$ ，证明 $\tau_{Z} \circ \Delta_{m} = \Delta_{m} \circ \tau_{Z}$ （其中右侧的 $\Delta_{m}$ 是上面在环 B[X] 中定义的映射，其中 B = A[Z]）。由此推出，在 A[X] 中我们有

$$
\Delta_ {m} \Delta_ {n} = \Delta_ {n} \Delta_ {m} = \binom {m + n} {m} \Delta_ {m + n}
$$

对于整数 $m, n \geqslant 0$ （参见 IV，第 8 页）。

b) 设 A 是特征为 p > 0 的环，并且对每个整数 $k \geqslant 0$ 令 $D_{k} = \Delta_{p^{k}}$ 。证明：若 $f \in A[X]$ 且 $g \in A[X^{p^{k}}]$ ，则 $D_{k}(fg) = g \cdot D_{k}f + f \cdot D_{k}g$ 。

每个多项式 $f \in \mathbf{A}[\mathbf{X}]$ 都可以唯一地写成形式 $f(\mathbf{X}) = \sum_{m=0}^{\infty} \mathbf{X}^{mp^k} g_m(\mathbf{X})$ ，其中 $\deg(g_m) < p^k$ ；证明

$$
\mathrm{D} _ {k} f (\mathbf {X}) = \sum_ {m = 0} ^ {\infty} m \mathbf {X} ^ {(m - 1) p ^ {k}} g _ {m} (\mathbf {X})
$$

并推导出 $D_{k}^{p}=0$。

c) 对于每个整数 m > 0，设 $m = \alpha_{0} + \alpha_{1}p + \cdots + \alpha_{k}p^{k}$ 为 m 在基 p 下的展开式（集合论，III，第 177 页），因而 $0 \leqslant \alpha_{j} < p$ （对于 $0 \leqslant j \leqslant k$ ）；假设 $\alpha_{k} \neq 0$ 。证明

$$
\Delta_ {m} = \left(\frac {1}{\alpha_ {0} !} D _ {0} ^ {\alpha_ {0}}\right) \left(\frac {1}{\alpha_ {1} !} D _ {1} ^ {\alpha_ {1}}\right) \dots \left(\frac {1}{\alpha_ {k} !} D _ {k} ^ {\alpha_ {k}}\right).
$$

（如果 $\Delta_m'$ 是该关系的右端，注意如果我们引入展开式 $f(\mathbf{X} + \mathbf{Y}) = \sum_{q=0}^{\infty} f_q(\mathbf{Y}) \mathbf{X}^q$ ，我们有 $\Delta_m' f(\mathbf{X} + \mathbf{Y}) = \sum_{q=0}^{\infty} f_q(\mathbf{Y}) \Delta_m'(\mathbf{X}^q)$ ，并推出它可以写成 $\Delta_m' f(\mathbf{X} + \mathbf{Y}) = f_m(\mathbf{X}) + \mathbf{Y} g(\mathbf{X}, \mathbf{Y})$ ，其中 $g$ 是一个多项式。）

## 解答

**a)** 在 $f(X+Y+Z)$ 中，先以 $Y$ 展开再平移 $X$，或者先用 $Z$ 平移再以 $Y$ 展开，比较 $Y^m$ 的系数，即得平移与 $\Delta_m$ 可交换。进一步比较 $Y^m Z^n$。逐次平移给出 $\Delta_m\Delta_n f$，直接用 $Y+Z$ 展开则给出 $\binom{m+n}{m}\Delta_{m+n}f$。交换 $Y,Z$ 又得 $\Delta_n\Delta_m$ 的同一式。

**b)** 在本书的约定下，正特征 $p$ 是素数。令 $q=p^k$。若 $g\in A[X^q]$，则 $g(X+Y)$ 仅含 $Y$ 的 $q$ 倍数次幂，因为 $(X+Y)^q=X^q+Y^q$。在乘积 $f(X+Y)g(X+Y)$ 中取 $Y^q$ 的系数，只有次数组合 $(q,0)$ 和 $(0,q)$ 可以出现，故得到所述 Leibniz 式。

把每个单项式指数按除以 $q$ 的商与余数分类，即得唯一展开 $f=\sum_m X^{mq}g_m$。因 $\deg g_m<q$，有 $D_kg_m=0$。又 $D_k(X^{mq})=mX^{(m-1)q}$（$m=0$ 时该项为零），故得到题给求和式。迭代 $p$ 次后，每个非零候选系数都是 $p$ 个连续整数的乘积，在特征 $p$ 为零。因此 $D_k^p=0$。

**c)** 只需比较两边在各 $X^d$ 上的值。由上一题，$D_j X^d$ 的系数是 $d$ 的第 $j$ 位 $p$ 进制数字。只要这位还非零，施加 $D_j$ 就把相应数字减一，且不改变其余数字。于是 $D_j^{\alpha_j}/\alpha_j!$ 的系数是该位数字对 $\alpha_j$ 的二项式系数，若该位不足则为零。各阶操作相乘后，得到系数 $\prod_j\binom{d_j}{\alpha_j}$，并把指数降为 $d-m$ 或得到零。上一题说明这个系数在 $A$ 中就是 $\binom dm$，与 $\Delta_m X^d$ 相同。各 $\alpha_j!$ 非零模 $p$，所以在 $A$ 中确为单位。

---
