## 题面

**第 6 题**

设 A 为 Grothendieck 环，I 为 A 的理想，$\widehat{\mathsf{A}}$ 为 A 关于 I-进拓扑的分离完备化。证明 $\widehat{\mathsf{A}}$ 是绝对正则 A-代数。（设 $\mathfrak{n}$ 为 $\widehat{\mathsf{A}}$ 的一个极大理想，$\mathfrak{m}$ 为其在 A 中的逆像；由习题 3 推出 $\widehat{\Lambda}_{\mathfrak{n}}$ 是绝对正则的 $\mathrm{A}_{\mathfrak{m}}$-代数。）

## 解答

$\widehat A$ 是 Noether、平坦于 $A$，且 $I\widehat A$ 在 Jacobson 根中。取其极大理想 $\mathfrak n$，缩回 $\mathfrak m$ 是包含 $I$ 的极大理想，由 $\widehat A/I\widehat A\simeq A/I$ 还得 $\mathfrak n=\mathfrak m\widehat A$。每个 $A/\mathfrak m^r$ 被 $I^r$ 杀掉，故其 $I$-进完备化是自身，即 $\widehat A/\mathfrak m^r\widehat A=A/\mathfrak m^r$。这些商是局部的，局部化不变。取逆极限得
$$
\widehat{(\widehat A)_{\mathfrak n}}\simeq\widehat{A_\mathfrak m}.
$$
右侧对 $A_\mathfrak m$ 绝对正则（$G$ 环性质），左侧又忠实平坦于 $(\widehat A)_\mathfrak n$。用习题 3(d) 下降，再用 3(b) 对所有极大点拼合，得 $\widehat A$ 对 $A$ 绝对正则。

---
