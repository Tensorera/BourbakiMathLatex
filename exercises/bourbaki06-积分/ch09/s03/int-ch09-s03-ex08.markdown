## 题面

设 T 为一个拓扑空间，m 为 $\mathfrak{B}(\mathrm{T})$ 到 R 中的一个有界、可数可加的映射（cf. Exer. 1d)）。用 T 表示具有下列性质的 T 的 Borel 子集 A 所成的集合：对每个 $\varepsilon > 0$，存在 T 中的闭集 F 与开集 U，使得 $F \subset A \subset U$，并且对 U - F 的每个 Borel 子集 B 有 $|m(B)| < \varepsilon$（换句话说，$|m|(\mathrm{U} - \mathrm{F}) < \varepsilon$）。证明 T 是 T 的子集所成的一个 σ-集环（先注意 $T \in T$，且 T 是一个集环；然后只须证明：若 $(\mathrm{A}_{n})_{n \in \mathbb{N}}$ 是 T 中两两不相交的元素组成的序列，则集合 $A = \bigcup_{n \in N} A_{n}$ 属于 T；为此，选取闭集 $F_{n}$ 与开集 $U_{n}$，使得 $F_{n} \subset A_{n} \subset U_{n}$ 且 $|m|(\mathrm{U}_{n} - \mathrm{F}_{n}) < \varepsilon / 2^{n}$，然后对充分大的 p 置 $F = F_{0} \cup \cdots \cup F_{p}$，并置 $U = \bigcup_{n \in \mathbf{N}} U_{n}$。

## 解答

由习题 1，$\nu=|m|$ 是有限正可数可加测度。题面两种误差条件都对任意正阈值量化，因而等价：若 $|m(B)|<\delta$ 对 $U\setminus F$ 的所有 Borel 子集成立，则 $m_+,m_-$ 在该集上分别不超过 $\delta$，故 $\nu(U\setminus F)\le2\delta$，选 $\delta<\varepsilon/2$ 即可。反向直接用全变差控制。

$T$ 本身用 $F=U=T$ 满足条件。若 $F\subset A\subset U$，则 $T\setminus U\subset T\setminus A\subset T\setminus F$，误差集相同，故对补集封闭。有限并用内闭集的有限并、外开集的并，其误差集包含在各误差集的并内，故为集合代数。只需再处理两两不交的列（任意可数并可逐次作差化为此类）。设 $A=\coprod_{n\ge0}A_n$，取 $F_n\subset A_n\subset U_n$ 使 $\nu(U_n\setminus F_n)<\varepsilon2^{-n-2}$。因为 $\nu$ 有限且 $A_n$ 两两不交，取 $p$ 使 $\nu(\bigcup_{n>p}A_n)<\varepsilon/2$。令 $F=\bigcup_{n\le p}F_n$、$U=\bigcup_{n\ge0}U_n$，则
$$
U\setminus F\subset \bigcup_{n\ge0}(U_n\setminus F_n)\ \cup\ \bigcup_{n>p}A_n,
$$
测度小于 $\varepsilon$。故对可数并封闭，得到 $\sigma$-代数。

---
