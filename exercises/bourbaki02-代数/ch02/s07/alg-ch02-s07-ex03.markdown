## 题面

(a) 设 G 是一个群，M 是 G 的一个无限子集。证明：若 $G'$ 是由 M 生成的 G 的子群，则 $\text{Card}(G') = \text{Card}(M)$ 。

(b) 设 $\mathbf{K}$ 为一个域， $\mathbf{M}$ 为 $\mathbf{K}$ 的一个无限子集。证明：若 $\mathbf{K}'$ 是 $\mathbf{K}$ 的由 $\mathbf{M}$ 生成的子域，则 $\operatorname{Card}(\mathbf{K}') = \operatorname{Card}(\mathbf{M})$ 。（考虑子集的两个序列 $(\mathbf{A}_n)_{n \geqslant 0}, (\mathbf{P}_n)_{n \geqslant 0}$ （这些子集属于 $\mathbf{K}$ ），使得 $\mathbf{A}_0 = \mathbf{M}$ ， $\mathbf{P}_n$ 是 $\mathbf{K}^*$ 的由 $\mathbf{A}_n \cap \mathbf{K}^*$ 生成的乘法子群，而 $\mathbf{A}_{n+1}$ 是 $\mathbf{K}$ 的由 $\mathbf{P}_n$ 生成的加法子群；然后应用 (a)。）

(c) 设 K 为一个域，I 为一个无限集；证明 $\operatorname{Card}(\mathbf{K}) \leqslant \dim(\mathbf{K}_{s}^{\mathbf{I}})$ 。（将其归结为 I = N 的情形，并用反证法论证。设 B 为 $K_{s}^{N}$ 的满足 $\operatorname{Card}(\mathbf{B}) < \operatorname{Card}(\mathbf{K})$ 的一组基，并设 L 为 K 中由 B 的所有元素的坐标生成的子域；则 $\operatorname{Card}(\mathbf{L}) < \operatorname{Card}(\mathbf{K})$ 。构造 K 中元素的一个序列 $(\xi_{n})_{n \geqslant 1}$ ，使得对所有 n， $\xi_{n}$ 不属于 K 中由 L 与诸 $\xi_{i}$ （其指标 i &lt; n ）生成的子域；然后应用习题 2，通过考虑点 $x = (\xi_{n})$ （属于 $K_{s}^{N}$ ）得出矛盾。）

(d) 由(c)可推出，对任意域K及任意无限集I，

$$
\dim (\mathrm{K} _ {s} ^ {\mathrm{I}}) = (\operatorname{Card} (\mathrm{K})) ^ {\operatorname{Card} (\mathrm{I})}
$$

(``Erdös-Kaplansky 定理'').

## 解答

**(a)** 令 $\kappa=|M|$。$G'$ 的每个元素是 $M\cup M^{-1}$ 中有限多个元素的积，而每个正有限长度的字集基数至多 $\kappa$，可数并仍至多 $\kappa$。又 $M\subseteq G'$，所以相等。

**(b)** 令 $\kappa=|M|$，构造题示的 $A_n,P_n$。因 $A_n\subseteq A_{n+1}$ 且各 $A_n$ 至少有 $\kappa$ 个元素，由 (a) 轮流施用于乘法群和加法群，得到每个集合的基数都不超过 $\kappa$。并集 $U=\bigcup_n A_n$ 在加减下稳定（可将有限多个元素送到同一后级加法群），且任意非零元素的逆与任意乘积在某个后续 $P_n$ 中，从而在 $U$ 中。它含 $1$，故为子域。任何含 $M$ 的子域都包含每一步所得的各群，故 $U=K'$，基数恰为 $\kappa$。这个论证也适用于非交换域。

**(c)** 由在选定的可数无限子集外补零，有 $K^{\mathbf N}$ 线性嵌入 $K^I$，所以只需 $I=\mathbf N$。若 $K$ 至多可数，坐标单位向量已给出可数无限线性无关集。若 $\kappa=|K|$ 不可数，反设存在基 $B$ 且 $|B|<\kappa$。其坐标总数至多 $\max(\aleph_0,|B|)<\kappa$。将这些坐标连同素子域作为生成元，所得子域 $L$ 仍有基数至多 $\max(\aleph_0,|B|)$，由 (b) 或有限表达式计数可知。

依次选 $\xi_j$ 不在由 $L,\xi_1,\ldots,\xi_{j-1}$ 生成的子域中，因每一步该子域的基数都小于 $\kappa$。向量 $\xi=(\xi_j)_j$ 是有限多个 $B$ 中基元的线性组合。由习题 2，其全部坐标都在 $L$ 和有限多个 $\xi_j$ 生成的子域内。但取大于这些 $j$ 的指标，就与递归选择矛盾。

**(d)** 设 $\delta=\dim K^I$。坐标单位向量给出 $\delta\ge |I|$，而 (c) 给出 $\delta\ge|K|$，所以 $\delta$ 无限。基的有限线性组合总数至多 $\max(\delta,|K|,\aleph_0)=\delta$，而基已提供 $\delta$ 个元素。于是 $\dim K^I=|K^I|=|K|^{|I|}$。

---
