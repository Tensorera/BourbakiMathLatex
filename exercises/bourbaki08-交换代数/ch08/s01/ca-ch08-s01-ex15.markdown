## 题面

**第 15 题**

沿用前一习题的记号，假设环 V 的剩余域与分式域同构（例如，当 $\mathrm{V} = k[[\mathrm{U}]]$ 时就是如此，其中域 $k$ 是带有域中系数的无穷多个不定元形式幂级数环的分式域）。令 $\sigma$ 为从 $\mathrm{V[T] / m_1}$ 到 $\mathrm{V[T] / m_2}$ 的同构。令 C 表示 $\mathrm{V[T]} = \mathrm{E}$ 的子环，它由 E 中那些模 $m_1$ 与 $m_2$ 的类在 $\sigma$ 下相互对应的元素组成。证明 C 是诺特环，且 $m_1m_2 = m_1 \cap m_2$ 是 C 的极大理想。证明 E 是 C 的整闭包（注意 $\mathrm{E} = \mathrm{C} + \mathrm{C}\cdot(\pi T - 1)$，且 $(\pi T - 1)^2 + (\pi T - 1)$ 属于 C）。

令 $\mathring{\mathrm{A}}$ 为局部环 $\mathbf{C}_{\mathfrak{m}_1\mathfrak{m}_2}$。则 A 是维数为 2 的整环，因而是串联的；$\mathbf{B} = \mathbf{E} \otimes_{\mathbb{C}} \mathbf{A}$ 是 $\mathring{\mathrm{A}}$ 的整闭包，是半局部诺特环，恰有两个极大理想 $\mathfrak{n}_1$ 和 $\mathfrak{n}_2$，并且有 $\dim(\mathbf{B}_{\mathfrak{n}_1}) = 1$，$\dim(\mathbf{B}_{\mathfrak{n}_2}) = 2$。

## 解答

写 $I=m_1\cap m_2=m_1m_2$、$u=\pi T-1$。由中国剩余定理，$E/I\simeq E/m_1\times E/m_2$，而 $C/I$ 是由 $\sigma$ 确定的对角域，故 $I$ 是 $C$ 的极大理想。$u$ 的两个剩余值为 $0,-1$，所以任一剩余对都能由对角域与它的 $u$ 倍线性组合得到；因 $I\subset C$，得 $E=C+Cu$。且 $u^2+u$ 两处均为零，属于 $I$，因此 $u$ 及 $E$ 整于 $C$。满足题设的一个直接例子是 $V=k[t]_{(t)}$，其中 $k=k_0(X_1,X_2,\ldots)$，此时剩余域 $k$ 同构于分式域 $k(t)$（重排可数超越基）。

证明 $C$ Noether：对 $C$ 的理想 $J$，从 $J$ 中选有限个元素在 Noether 环 $E$ 中生成 $JE$，以它们在 $C$ 中生成 $J_0$。因 $IE\subset C$，有 $IJE\subset J_0$。故 $J/J_0$ 是有限维 $C/I$ 向量空间 $JE/(IJE+J_0)$ 的子空间（$JE/IJE$ 是有限 $E/I$-模，而 $E/I$ 对 $C/I$ 为二维）。提升一组基加到原生成元上即有限生成 $J$。

取非零 $c\in I$，$cE\subset C$ 说明 $C$ 与 $E$ 同分式域。$E=V[T]$ 是整闭域（DVR 为 UFD，其多项式环亦然），且已知整于 $C$，故为其整闭包。局部化给出 $B=(C\setminus I)^{-1}E$ 为 $A=C_I$ 的整闭包。它的极大理想恰为扩张的 $m_1,m_2$（收缩到 $I$，再用 $E/I$ 的两个分量）。在这两点局部化与原来的 $E_{m_i}$ 相同，高度由第 14 题分别为一、二。于是 $\dim B=2$，且由整扩张的升链及不可比性 $\dim A=2$。在维数至多二的环中，给定两个素理想之间若有中间项，饱和链只能长度二；若没有则只能长度一。故 $A$ 串联。

---
