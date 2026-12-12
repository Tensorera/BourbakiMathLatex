## 题面

**第 28 题**

设 $k$ 为域，$\mathbf{A}_0$ 为两个无穷未定元族的多项式环 $k[\mathrm{X}_n, \mathrm{Y}_n]_{n \in \mathbf{Z}}$。设 $G$ 为一个无穷单生成群（从而同构于 $\mathbf{Z}$），并设 $\sigma$ 为 $\mathcal{G}$ 的一个生成元。$G$ 定义为在 $\mathbf{A}_0$ 上作用，其条件为 $\sigma(\mathrm{Y}_n) = \mathrm{Y}_n$ 与 $\sigma(\mathrm{X}_n) = \mathrm{X}_{n+1}$（对所有 $n \in \mathbf{Z}$）。设 $\Im$ 为 $\mathbf{A}_0$ 中由元素 $\mathrm{Y}_n(\mathrm{X}_n - \mathrm{X}_{n+1})$（对所有 $n \in \mathbf{Z}$）生成的理想，并设 $A$ 为商环 $A_0 / \Im$；由于 $\sigma(\Im) \subset \Im$，群 $\mathcal{G}$ 通过过渡到商也在 $A$ 上作用。设 $S$ 为 $A$ 中由诸 $Y_n$ 在 $A$ 中的典范像生成的乘性子集，于是 $S$ 由在 $G$ 下不变的元素组成。证明 $S^{-1}(A^{\mathcal{G}}) \neq (S^{-1}A)^{\mathcal{G}}$。

## 解答

题设的作用不能下降到给定商环。事实上令 $Y_0=1$、其余 $Y_i=0$，且令 $X_0=X_1=0$、$X_2=1$。所有生成关系的像为零，但
$\sigma\bigl(Y_0(X_0-X_1)\bigr)=Y_0(X_1-X_2)$ 的像为 $-1$，所以 $\sigma(\Im)\nsubseteq\Im$。

更一般地，若有限生成群 $\mathcal G=\langle g_1,\ldots,g_r\rangle$ 确实作用于环 $A$，且 $S\subset A^{\mathcal G}$，则题列两边必相等。若 $a/s$ 在 $S^{-1}A$ 中不变，对于每个 $g_i$ 可取 $t_i\in S$ 使 $t_i(g_i(a)-a)=0$。令 $t=\prod_i t_i$，则 $ta$ 被各生成元固定，故 $a/s=ta/(ts)$ 来自 $S^{-1}(A^{\mathcal G})$；反向包含显然。因此无限循环群也不能给出所称反例。

若把目标改为给出某个无限群作用的反例，可以取
$$
A=k[X,(U_n,Y_n)_{n\ge0}]/(Y_nU_n:n\ge0),\qquad
\mathcal G=\bigoplus_{n\ge0}\mathbb Z
$$
，使第 $n$ 个生成元固定 $U_i,Y_i$，并送 $X$ 到 $X+U_n$。这些代换可逆、相互交换且保持关系。令 $S$ 由 $Y_n$ 生成。局部化令所有 $U_n$ 为零，故 $S^{-1}A=k[X,Y_n^{\pm1}:n\ge0]$，群作用平凡。若 $a\in A^{\mathcal G}$，取一个仅用到有限下标的多项式代表，再选未出现的 $n$。令 $Y_n=0$、$U_i=0$ 对 $i\ne n$，保留 $U_n$；这给出到多项式环的同态。在这个像中，$a$ 的代表是将各 $U_i$ 置零后的 $P(X,Y_i)$，不变性给出 $P(X+U_n,Y_i)=P(X,Y_i)$。令 $X=0$ 即知 $P$ 与 $X$ 无关。因此 $S^{-1}(A^{\mathcal G})$ 的像仅是 $k[Y_n^{\pm1}:n\ge0]$，不能包含 $X$。

---
