## 题面

**第 6 题**

设 A 为正则局部环，$(x_{1},\ldots,x_{n})$ 与 $(y_{1},\ldots,y_{n})$ 为 $m_{A}$ 中元素的极大割序列，分别生成理想 x 与 y。假设 $y \subset x$，于是存在 A 的元素 $a_{ij}$，使得 $y_{i} = \sum_{j} a_{ij} x_{j}$ 对 $1 \leqslant i \leqslant n$ 成立。证明 $\det(a_{ij})$ 在 A/y 中的类不依赖于所选取的矩阵 $(a_{ij})$，且其零化子是 x 的像；特别地，有 $\det(a_{ij}) \neq 0$（证明典范同态 $\operatorname{Ext}_{\mathrm{A}}^{n}(\mathrm{A}/x,\mathrm{A}) \to \operatorname{Ext}_{\mathrm{A}}^{n}(\Lambda/\mathfrak{y},\Lambda)$ 是单射，再利用 Koszul 复形证明它与由比率为 $\det(a_{ij})$ 的乘法映射诱导的同态 A/x → A/y 等同）。

## 解答

两组极大割序列在正则局部环中都是长 $n$ 的正则序列，故 Koszul 复形给 $\operatorname{Ext}^n(A/\mathfrak x,A)\simeq A/\mathfrak x$ 与 $\operatorname{Ext}^n(A/\mathfrak y,A)\simeq A/\mathfrak y$（用给出的有序生成元确定顶基）。由 $A/\mathfrak y\twoheadrightarrow A/\mathfrak x$ 的核为有限长度，且对有限长度模的 $\operatorname{Ext}^i(-,A)$ 在 $i<n$ 消失，Ext 长列给所述单射。

矩阵 $a$ 在生成元上给 $K(\mathbf y)\to K(\mathbf x)$ 的链映射，取各外幂得各次映射，顶次为乘 $\det a$。对偶后它就是上述规范 Ext 映射，故 $\det a\bmod\mathfrak y$ 是规范映射在 $1$ 上的像，与 $a$ 无关。因映射单射，其零化子恰为 $\mathfrak x/\mathfrak y$，特别该类非零。

---
