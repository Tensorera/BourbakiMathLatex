## 题面

**第 18 题**

设 A 为一个环，$\mathfrak{a}$ 为 A 的一个理想。对于每个元素 $a \in \mathbf{A}$，以 $\nu_{\mathfrak{a}}(a)$ 表示整数 $\nu \in \mathbf{N}$ 中满足 $a \in \mathfrak{a}^{\nu}$ 者的集合的上界。

**a)** 证明若 $a \notin \bigcap_{k=0}^{\infty} \mathfrak{a}^k$，则序列 $\left(\frac{\nu_{\mathfrak{a}}(a^k)}{k}\right)$ 收敛。以 $\overline{\nu}_{\mathfrak{a}}(a)$ 表示其极限。若

$a \in \bigcap_{k=0}^{\infty} \mathfrak{a}^{k}$，则置 $\overline{\nu}_{\mathfrak{a}}(a) = +\infty$。

**b)** 证明对于所有 $a \in \mathbf{A}$，有 $\overline{\nu}_{\mathfrak{a}}(a) = \overline{\nu}_{\mathfrak{a}}(a)$，并由此推出下列条件等价：

**(i)** $\overline{\nu}_{\mathfrak{a}}(a)\geqslant 1,$

**(ii)** $a \in \overline{\mathfrak{a}}$.

（研究 a) 中所考察序列的单调性。）

## 解答

**a)** 写 $u_k=\nu_{\mathfrak a}(a^k)$（允许 $+\infty$）。由理想幂乘法，$u_{k+l}\ge u_k+u_l$。固定 $j\ge1$，令 $k=qj+r$，则 $u_k/k\ge q u_j/k$。故下极限至少为每个 $u_j/j$，而上极限至多为其上确界。因此极限在 $[0,+\infty]$ 存在，等于 $\sup_j u_j/j$。若某项无穷，后续各项也无穷；若 $a$ 本在所有理想幂中，则一开始就是这种情形。通常 $u_k/k$ 本身不单调，但取下标为 $j!$ 时按同一超可加性单调并有相同上确界。

**b)** 法文原文比较的是 $\bar\nu_{\mathfrak a}(a)=\bar\nu_{\overline{\mathfrak a}}(a)$，题面两边误写相同。由包含，一方向直接。反方向，若 $a^k\in(\overline{\mathfrak a})^r$，所写成员关系只用到有限个关于 $\mathfrak a$ 整的元素。把这些加入 $\mathfrak a$ 得 $\mathfrak b$，其 Rees 环有限于 $P(\mathfrak a)$，所以存在 $s$ 使 $\mathfrak b^{s+n}=\mathfrak a^n\mathfrak b^s$ 对所有 $n\ge0$ 成立（习题 9，有限个增加的生成元足够）。于是对充分大 $j$，
$$
a^{kj}\in\mathfrak b^{rj}\subseteq\mathfrak a^{rj-s},
$$
故 $\bar\nu_{\mathfrak a}(a)\ge r/k$。取上确界给另一方向。特别 $a\in\overline{\mathfrak a}$ 蕴涵 $\bar\nu_{\mathfrak a}(a)\ge1$，对任意环成立。

逆命题在任意环中是假的。用习题 9 的 $A=k+y k[y,z]$、$\mathfrak a=yA$ 及 $a=yz$；有 $\nu_{\mathfrak a}(a^k)=k-1$，因为 $a^k/y^{k-1}=y z^k\in A$，而 $a^k/y^k=z^k\notin A$。故极限为 $1$，但比较整方程模 $y$ 已证明 $a\notin\overline{\mathfrak a}$。

在 Noether 环中，Rees 估值定理给回逆向。先按习题 10 在每个极小素商上检验整性；若理想像为零而 $a$ 的像非零，原处所有正次幂只可能有阶零，已经使原极限小于 $1$。在其余非零理想的整环分支上，对每个 Rees 估值 $v$，$a^k\in\mathfrak a^j$ 推出 $k v(a)\ge jv(\mathfrak a)$，所以 $\bar\nu_{\mathfrak a}(a)\ge1$ 推出 $v(a)\ge v(\mathfrak a)$。估值对整闭包的刻画便得结论。[Swanson–Huneke，整闭包，第 6、10 章](https://www.math.purdue.edu/~iswanso/book/SwansonHuneke.pdf)

---
