## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换幺 Banach 代数，$x \in A$。设 S 为 X(A) 的一个对 Jacobson 拓扑闭的子集，且 f 为在 $(\mathcal{G}x)(\mathrm{S})$ 的一个邻域中全纯的复值函数。存在 $y \in A$ 使在 S 上 $Gy = f \circ Gx$。（设 I 为诸 $\chi \in S$ 的核的交。在 A/I 中使用泛函演算。）

## 解答

若 $S=\varnothing$ 结论直接成立。否则置 $I=\bigcap_{\chi\in S}\ker\chi$，它是闭理想。Jacobson 闭性给出 $X(A/I)$ 在商映射下恰与 $S$ 对应。因此 $x+I$ 的谱等于 $(\mathcal Gx)(S)$。在 $A/I$ 中对 $x+I$ 作全纯演算，取 $y\in A$ 提升所得的 $f(x+I)$。对每个 $\chi\in S$，演算与特征相容，故 $\chi(y)=f(\chi(x))$。

---
