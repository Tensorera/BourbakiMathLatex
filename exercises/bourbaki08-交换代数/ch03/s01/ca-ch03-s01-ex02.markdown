## 题面

**第 2 题**

设 A 是 Z 型分次交换环，且 $A_{n}=0$ 对 n<0 成立。对于所有 $n\geqslant0$，令 $A_{[n]}$ 表示 A 的分次理想 $\bigoplus_{m\geqslant n}A_{m}$；A-代数 $A^{\sharp}=\bigoplus_{n\geqslant0}A_{[n]}$ 是一个按 $A_{[n]}=A_{n}^{\sharp}$ 分次的环；对于所有 $f\in A_{d}(d>0)$，令 $f^{\sharp}$ 表示 $A^{\sharp}$ 中的元素，除次数 d 的分量等于 f 外，其余分量均为零。

**(a)** 证明：若 $f \in \mathbf{A}_d$ 且 $d > 0$，则环 $\mathrm{A}_{(f^{\sharp})}^{\sharp}$ 同构于 $(\mathbf{A}_f)^{\geqslant}$（记号见习题 1）。

**(b)** $\mathbf{A}^{\natural}$ 是有限生成 A-代数的充要条件是 $\mathbf{A}$ 是有限生成 $\mathbf{A}_0$-代数。

**(c)** 要使 $\mathbf{A}_{n+1}^{\natural} = \mathbf{A}_1^{\natural}\mathbf{A}_n^{\natural}$（分别使 $\mathbf{A}_n^{\natural} = (\mathbf{A}_1^{\natural})^n$）在 $n \geqslant n_0$ 时成立，其充要条件是 $\mathbf{A}_{n+1} = \mathbf{A}_1\mathbf{A}_n$（分别 $\mathbf{A}_n = (\mathbf{A}_1)^n$）在 $n \geqslant n_0$ 时成立。

## 解答

用变量 $T$ 将 $A^\sharp$ 写成 $A[T]$ 中的子环 $\bigoplus_n A_{[n]}T^n$，则 $f^\sharp=fT^d$。

**(a)** 令
$$
\frac{aT^{nd}}{(fT^d)^n}\longmapsto \frac a{f^n}\qquad(a\in A_{[nd]}).
$$
系数有相同的分母消去规则，故良定义且单射；它的像恰为 $A_f$ 次数非负的元素，因为分子在 $A$ 中各齐次分量的次数都至少为 $nd$，任一有限个这样的分式也可用共同分母表示。

**(b)** 若 $A$ 由有限个正次数齐次元 $x_i$ 在 $A_0$ 上生成，记 $d_i=\deg x_i$。则 $A^\sharp$ 由所有 $x_iT^j$（$1\le j\le d_i$）在 $A$ 上生成：原次数至少为 $n$ 的单项式中，各因子的次数容量之和至少为 $n$，可将 $n$ 分配给各因子使各自指数不超过容量。乘积就是该单项式乘 $T^n$。

反之，令 $u_iT^{n_i}$ 是 $A^\sharp$ 的有限个生成元，取其两种分次的分量后，可令 $n_i>0$、$u_i$ 在 $A$ 中齐次且 $\deg u_i\ge n_i$。任取 $a\in A_d$，把 $aT^d$ 写成在这些生成元上的多项式，然后保留 $T$ 次数及 $A$ 次数均为 $d$ 的项。每项中各 $\deg u_i$ 至少为 $n_i$，故等号迫使 $A$ 中的系数在 $A_0$ 内，且有贡献的 $u_i$ 都满足 $\deg u_i=n_i$。消去 $T^d$，便得 $A$ 由有限个这样的 $u_i$ 生成。

**(c)** 将 $A^\natural$ 按本题定义读为 $A^\sharp$。从等式 $A_{[n+1]}=A_{[1]}A_{[n]}$ 取原分次的次数 $n+1$ 部分，得到 $A_{n+1}=A_1 A_n$。若后者对所有 $n\ge n_0$；则对任意 $m\ge n+1$，$A_m=A_1 A_{m-1}$ 落在 $A_{[1]}A_{[n]}$，给出反向。类似地，$A_{[n]}=(A_{[1]})^n$ 的次数 $n$ 部分是 $A_n=(A_1)^n$。若后者对所有 $n\ge n_0$，则对于 $m\ge n$，$A_m=(A_1)^m\subseteq (A_{[1]})^n$，给出反向。

---
