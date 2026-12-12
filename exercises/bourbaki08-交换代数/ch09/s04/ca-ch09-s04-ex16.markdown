## 题面

**第 16 题**

设 A 是一个诺特整环，$\overline{\mathbf{A}}$ 是 A 在其分式域的一个有限扩张中的整闭包，B 是一个包含 A 且包含于 $\overline{\mathbf{A}}$ 的环。置 $\mathbf{Y} = \operatorname{Spec}(\mathbf{B})$ 和 $\mathbf{X} = \operatorname{Spec}(\mathbf{A})$。我们拟证明 Y 是一个诺特空间。设 $(f_n)_{n \in \mathbb{N}}$ 是 B 的元素序列。对于 $n \in \mathbb{N}$，令 $\mathbf{U}_n = \operatorname{Spec}(\mathbf{B}_{f_n})$ 为由 $f_n$ 定义的 Y 的开子集。置 $\mathbf{U} = \bigcup_{n \in \mathbb{N}} \mathbf{U}_n$，$\mathbf{F}_n = \mathbf{U} - \bigcup_{0 \leqslant m \leqslant n} \mathbf{U}_m$。我们把 $\overline{\mathbf{F}}_n$ 记为 $\mathbf{F}_n$ 在 Y 中的闭包，把 $\mathbf{G}_n$ 记为 $\mathbf{F}_n$

在 X 中的像，把 $\overline{\mathbf{G}}_n$ 记为 $\mathbf{G}_n$ 在 X 中的闭包，把 $\mathbf{B}_n$ 记为满足 $\operatorname{Spec}(\mathbf{B}_n) = \overline{\mathbf{F}}_n$ 的 B 的约化商环，把 $\overline{f}_n$ 记为 $f_n$ 在 $\mathbf{B}_n$ 中的像。

**a)** 有 $\mathbf{F}_n = \mathbf{V}(\overline{f}_n\mathbf{B}_n)\cap \mathbf{U}$ 对于每个 $n\in \mathbf{N}$。

**b)** 假设对于某个整数 $n \in N$，$\overline{F}_{n}$ 只有有限多个不可约分支。则 $V(\overline{f}_{n}B_{n})$ 只有有限多个不可约分支。（应用习题 15 的结果，同时使用习题 11(a)。）

**c)** 对于每个 $n\in\mathbf{N}$，$\mathbf{F}_{n}$ 只有有限多个不可约分支。

**d)** 若 $\mathbf{A}_n$ 是满足 $\operatorname{Spec}(\mathbf{A}_n) = \overline{\mathbf{G}}_n$ 的 A 的约化商环，则 $\mathbf{A}_n$ 的极小素理想属于 $\mathbf{G}_n$。

**e)** 令 $n \in \mathbf{N}$，且 $\mathfrak{x}$ 是 $\mathbf{A}_n$ 的这样一个极小素理想。则存在一个整数 $n' > n$，使得 $\mathbf{F}_{n'}$ 不包含 $\mathbf{Y}$ 中位于 $\mathfrak{x}$ 之上的点，并且 $\mathfrak{x}$ 不属于 $\overline{\mathbf{G}}_{n'}$。（使用习题 11(a)。）

**f)** 当 n 足够大时，$F_{n}$ 为空。

## 解答

**a)** $F_n=U\cap V(f_0,\ldots,f_n)$，故它是其闭包中的开稠密子集，且 $\overline F_n\subset V(f_n)$。因而 $F_n=\overline F_n\cap U=V(\overline f_nB_n)\cap U$。

**b)** $B_n$ 在 $A_n$ 上整。由于 $B\subset\overline A$ 且 $\overline A$ 在 $B$ 上整，$B$ 的任一素理想都可提升到 $\overline A$。由习题 11 a)，其剩余域在收缩素理想的剩余域上有限（它嵌入相应的有限扩张）。于是若 $\overline F_n$ 只有有限个不可约分支，习题 15 适用于 $A_n\to B_n$，给出断言。

**c)** 可在 a), b) 中对 $F_{n+1}$ 使用 $\overline F_n$ 和 $f_{n+1}$：$F_{n+1}=\overline F_n\cap U\cap V(f_{n+1})$。从 $\overline U$ 起作同样的第一步，$\overline U$ 为空或为 $Y$（$B$ 整）。因此归纳地各 $F_n$ 都是有限个不可约集与开集 $U$ 的交的并，只有有限个不可约分支；其闭包也有此性质。

**d)** 整态射是闭的，故 $\overline G_n$ 等于 $\overline F_n$ 的像。后者的每个不可约分支的泛点都属于 $F_n$，因为 $F_n$ 在闭包中开稠密；其像是该分支的闭像的泛点。由有限并可知 $\overline G_n$ 的各极小素点均在 $G_n$ 中。

**e)** $\overline A$ 在 $x$ 之上的素理想有限（习题 11 a)），而由上升定理 $B$ 的纤维点都从中得到，故该纤维有限。因为 $\bigcap_n F_n=\varnothing$，可取 $n'>n$ 使 $F_{n'}$ 避开整个纤维。若 $x\in\overline G_{n'}$，则它是该闭集某个泛点的特殊化；由于它已经是 $\overline G_n$ 的泛点之一，这个泛点只能是 $x$，与 d) 及已避开的纤维矛盾。

**f)** $X$ 是 Noether 空间，闭集降链 $\overline G_n$ 最终稳定；若稳定值非空，则 e) 会将它的一个泛点排除，矛盾。故最终 $G_n$ 及 $F_n$ 为空。由此任意可数族的基本开集的并都是有限子并。若有不具有有限子覆盖的任意基本开集族，则能递归挑出一个并严格递增的可数子族，矛盾。因此 $Y$ 中每个开集拟紧，即 $Y$ Noether。

---
