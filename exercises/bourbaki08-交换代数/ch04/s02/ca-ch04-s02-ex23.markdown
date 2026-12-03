## 题面

**第 23 题** ¶

设 A 是环。若 A-模 E 是有限生成的，且 E 的每个子模在 E 中都有一个准素分解，则称 E 为 Lasker 模。

**(a)** 要使有限生成 A-模 E 是 Lasker 模，必须且只需它满足下面两条公理：

$(\mathbf{LA}_{\mathbf{I}})$ 对每个子模 $\mathbf{F}$ （$\mathbf{E}$ 的）及每个素理想 $\mathfrak{p}$ （$\mathbf{A}$ 的），$\mathbf{F}$ 关于 $\mathfrak{p}$ 在 $\mathbf{E}$ 中的饱和都形如 $\mathbf{F}:(a)$ ，其中某个 $a\notin\mathfrak{p}$ 。

$(\mathbf{L}\mathbf{A}_{\mathrm{II}})$ 对每个子模 $\mathbf{F}$ （$\mathbf{E}$ 的），每个递减序列 $(\mathrm{sat}_{\mathbf{S}_{n}}(\mathbf{F}))$ （其中 $(\mathbf{S}_{n})$ 是 $\mathbf{A}$ 的乘性子集的任意递减序列）都是平稳的。

（为证条件充分，先用 $(\mathrm{LA}_{\mathrm{I}})$ 及习题 18 (a) 与 22 (a) 证明：对 E 的每个子模 F，存在 E 的子模 Q，它关于某个理想 $p \supset F: E$ 是准素的，且存在子模 $G = F + aE$ ，其中 $a \notin p$ ，使得 $F = Q \cap G$ 。然后用反证法论证：证明这时将存在无穷序列 $(\mathbf{Q}_{n})$ （由 E 的 $p_{n}$ -准素子模组成）与 E 的子模的严格递增序列 $(\mathbf{G}_{n})$ ，使得若记 $H_{n} = Q_{1} \cap Q_{2} \cap \cdots \cap Q_{n}$ ，则：(1) $F = H_{n} \cap G_{n}$ ；(2) $G_{n}$ 在含 $G_{n-1}$ 且使 $\mathbf{F} = \mathbf{H}_n \cap \mathbf{G}$ 的诸子模 G 之中是极大的；(3) 存在 $a_n \notin p_n$ 使 $a_n \mathrm{E} \subset \mathrm{G}_n$ 。再证明，若 $\mathrm{S}_n = \bigcap_{1 \leqslant i \leqslant n} (\mathrm{A} - p_i)$ ，则 $\mathrm{S}_n$ 与 $\mathrm{G}_n: \mathrm{E}$ 相交，并由此推出 $\operatorname{sat}_{\mathrm{S}_n}(\mathrm{F}) = \mathrm{H}_n$ 。最后借助 $(\mathrm{LA}_{\mathrm{II}})$ 完成证明。）

\* (b) 给出一个环 A 的例子，使得 A-模 A 不满足 $(\mathrm{LA}_{\mathrm{I}})$ ，但其中每个理想 $a \subset A$ 都不可约，且 A 的所有乘性子集 S 的饱和 $\operatorname{sat}_{\mathrm{S}}(a)$ 组成的集是有限的（参见习题 19）。 *

**(c)** 设 K 是域，$B = K[[X]]$ 是 K 上的形式幂级数代数，m 是 B 中由无常数项的形式幂级数组成的极大理想。在乘积代数 $B^{N}$ 中，考虑由 1 与理想 $n = m^{(N)}$ 生成的子代数 A。证明在 A 中，异于 n 的素理想只有那样的理想，它们是 n 中除一个分量理想外所有分量理想的直和；于是 A 的素理想的严格递增序列至多含两个元素。设 $a \neq A$ 是 A 的理想，S 是 A 的不与 a 相交的乘性子集；若 $a_{n}$ （相应地 $S_{n}$ ）是 a（相应地 S）在 $B_{n}$ （$B^{N}$ 的第 n 个因子）上的投影，证明 $\text{sat}_{S}(a)$ 是诸理想 $\text{sat}_{S_{n}}(a_{n})$ 的直和（注意，若 $s \in S$ ，$s_{n} \in S_{n}$ 是 s 的第 n 个投影，且 $x_{n} \in \text{sat}_{S_{n}}(a_{n})$ 使得 $s_{n}x_{n} \in a_{n}$ ，则 $s^{2}x_{n} \in a$ ）。由此推出 A 满足公理 $(\mathbf{LA}_{\mathbf{I}})$ 但不满足 $(\mathbf{LA}_{\mathbf{II}})$ （用习题 20 (b)）。

**(d)** 证明：若 A-模 E 满足公理 $(\mathrm{LA}_{\mathrm{I}})$ ，则 E 的每个子模都是 E 中一个准素子模族（有限或无限）的交（像 (a) 中那样论证，用超限归纳法）。

**(e)** 设 E 是有限生成 A-模，$E' \subset E$ 是有限生成子模。要使 E 是 Lasker 模，必须且只需 $E'$ 与 $E/E'$ 都是 Lasker 模。特别地，若 A 是 Lasker 环，则每个有限生成 A-模都是 Lasker 模。若 E 是 Lasker A-模，则对 A 的每个乘性子集 S，$S^{-1}E$ 是 Lasker $S^{-1}A$ -模。

## 解答

---
