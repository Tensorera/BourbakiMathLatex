## 题面

**第 13 题** ¶

（本习题中假设 K 上的每个投射模都是自由的；例如当 K 为主理想整环时即如此。）

令 $\mathfrak{l} = \sum_{n=1}^{\infty} \mathfrak{l}_n$ 是一个具有由齐次元素组成的基本族 B 的分次李代数，并令 $\mathfrak{h}$ 是 $\mathfrak{l}$ 的一个分次李子代数；作为模看，它是 $\mathfrak{l}$ 的一个直因子。

**(a)** 对所有 $i \geqslant 0$，令 $\mathfrak{l}^{(i)}$ 为 $\mathfrak{l}$ 的分次子代数，满足

$$
\begin{array}{l l} \mathfrak {l} _ {j} ^ {(i)} = \mathfrak {h} _ {j} & \text { if } j \leqslant i. \\ \mathfrak {l} _ {j} ^ {(i)} = \mathfrak {l} _ {j} & \text { if } j > i. \end{array}
$$

于是 $l = \ell^{(0)} \supset \ell^{(1)} \supset \cdots \supset \mathfrak{h}$。证明通过对 $i$ 归纳，存在一个记作 $B^{(i)}$ 的 $\ell^{(i)}$ 的基本族，且由齐次元素组成，使得 $B^{(i-1)}$ 中以及 $B^{(i)}$ 中次数 $< i - 1$ 的元素相同。（假设 $B^{(i-1)}$ 已构造。令 $m_i$ 为 $l_i = l_i^{(i-2)}$ 与由 $b_j$（其中 $j < i$）生成的子代数的交，并令 $b_i$ 为 $l_i$ 中由 $B^{(i-1)}$ 中次数为 $i$ 的元素生成的子模。归纳假设蕴含 $l_i = m_i \oplus b_i$。由于 $m_i \subset b_i$，可以将 $b_i$ 分解为 $b_i = y_i \oplus b_i$，从而 $b_i = m_i \oplus b_i$；由关于 K 的假设，模 $y_i$ 和 $b_i$ 是自由的；

必要时改变 $\mathrm{B}^{(i-1)}$ 中次数为 i 的元素，可以假设 $b_{i}$ 由 $\mathrm{B}^{(i-1)}$ 的一个子集生成。将习题 11 应用于 $\mathfrak{l}^{(i-1)}$ 及其理想 $\mathfrak{l}^{(i)}$，得到一个记作 $\mathrm{B}^{(i)}$ 的 $\mathfrak{l}^{(i)}$ 的基本族，具有所需性质。）

**(b)** 由 (a) 推出 $\mathfrak{h}$ 具有由齐次元素组成的基本族。

## 解答

**(a)** 每个 $\mathfrak h_j$ 都是 $\mathfrak l_j$ 的模直因子：从 $\mathfrak l$ 到 $\mathfrak h$ 的模投影限制到 $\mathfrak l_j$，再取次数 $j$ 分量即可。题给各 $\mathfrak l^{(i)}$ 确是子代数，因为次数和若不超过 $i$，两个正次数因子都已在 $\mathfrak h$ 中。

设 $B^{(i-1)}$ 已得。由自由李代数按生成元的次数分次，$\mathfrak l_i$ 是 $M_i\oplus A_i$，其中 $M_i$ 为较低次数生成元的括号所得的次数 $i$ 分量，$A_i$ 是次数恰为 $i$ 的基本元张成。因为低于 $i$ 的分量已属于 $\mathfrak h$，有 $M_i\subset\mathfrak h_i$；题中所印的有关包含关系应理解为这一式。于是
$$
\mathfrak h_i=M_i\oplus(A_i\cap\mathfrak h_i).
$$
又 $\mathfrak l_i/\mathfrak h_i$ 是投射模，故 $A_i$ 可分为 $A_i\cap\mathfrak h_i$ 与一个自由补模，两因子都是投射模，从而按假设均自由。更换 $A_i$ 的基为两个因子基的并，仍得到自由基本族，因为此线性换基在整组自由生成元上可逆地延拓。

设 $Y$ 是上述补模的基，$Z$ 是替换后基本族的其余元素。将 $Y$ 任意全序化。由次数，$\mathfrak l^{(i)}$ 正是从 $\mathfrak l^{(i-1)}$ 到以 $Y$ 为基而集中在次数 $i$ 的交换李代数的映射之核：它比原代数只缩小了次数 $i$ 的指定补模。第 11 题给出该核的齐次基本族。该基本族含所有次数 $<i$ 的原基本元（在 $Z$ 中，取 $m=0$）；所有新出现的非平凡伴随算子项的次数都大于 $i$。这比所需的较低次数稳定性更强。

**(b)** 对每个次数 $d$，上述构造保证基本族的次数 $d$ 部分在步骤 $i>d$ 后不再变化。取各次数的最终基本元组成 $B_\infty$，它们属于 $\mathfrak h$。任一 $\mathfrak h_d$ 的元素可在充分晚的 $\mathfrak l^{(i)}$ 中用该阶段基本族表示；齐次次数为 $d$ 意味着只需次数不超过 $d$ 的基本元，已全部属于 $B_\infty$。所以它生成 $\mathfrak h$。任何有限的李关系则可在同一个充分晚的基本族中检验，因为其所用生成元有限；该基本族自由，故没有非零关系。于是 $B_\infty$ 是题求的齐次基本族。

---
