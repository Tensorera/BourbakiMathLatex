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

---
